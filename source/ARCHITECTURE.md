# Main Loop Architecture

## Program Lifecycle

```mermaid
flowchart TD
    A([Start]) --> B

    subgraph INIT["Initialization (lines 110–568)"]
        B[Create VkInstance] --> C[Select Physical Device\n& Queue Family]
        C --> D[Create VkDevice + VkQueue]
        D --> E[Init VmaAllocator]
        E --> F[Create SDL Window\n+ VkSurfaceKHR]
        F --> G[Create VkSwapchainKHR\n+ Image Views]
        G --> H[Create Depth Image\n+ View]
        H --> I[Load Mesh → VkBuffer\nvertex + index]
        I --> J[Create ShaderData Buffers\nx2 per frame-in-flight]
        J --> K[Create Sync Objects\nfences × 2, semaphores]
        K --> L[Create VkCommandPool\n+ CommandBuffers × 2]
        L --> M[Load Textures × 3\nVkImage + VkSampler]
        M --> N[Create Descriptor Set\nLayout + Pool + Set]
        N --> O[Compile Shader\nSlang → SPIR-V → VkShaderModule]
        O --> P[Create VkPipeline\n+ PipelineLayout]
    end

    P --> LOOP

    subgraph LOOP["Main Render Loop (lines 573–755)"]
        Q[Per-Frame Iteration]
    end

    LOOP --> CLEANUP

    subgraph CLEANUP["Cleanup (lines 757–792)"]
        R[vkDeviceWaitIdle] --> S[Destroy Sync Objects\nFences + Semaphores]
        S --> T[Destroy Buffers\nShaderData + Vertex/Index]
        T --> U[Destroy Images\nDepth + Swapchain Views + Textures]
        U --> V[Destroy Descriptors\nPool + Layout]
        V --> W[Destroy Pipeline\n+ PipelineLayout]
        W --> X[Destroy Swapchain\n+ Surface + CommandPool]
        X --> Y[Destroy VmaAllocator\n+ VkDevice + VkInstance]
        Y --> Z[SDL_DestroyWindow\nSDL_Quit]
    end

    Z --> END([End])
```

---

## Per-Frame Render Loop

```mermaid
flowchart TD
    START(["Frame Start\n(frameIndex = 0 or 1)"]) --> SYNC

    subgraph SYNC["1 · Frame Synchronization"]
        S1["vkWaitForFences\n(fences[frameIndex])"] --> S2
        S2["vkResetFences\n(fences[frameIndex])"] --> S3
        S3["vkAcquireNextImageKHR\n→ imageIndex\nsignals imageAcquiredSemaphores[frameIndex]"]
    end

    SYNC --> CPU

    subgraph CPU["2 · Update CPU Data"]
        C1["Build ShaderData:\n• projection / view matrices\n• model[0..2] with rotations\n• selected object index\n• light position"] --> C2
        C2["memcpy → shaderDataBuffers[frameIndex]\n(host-mapped buffer)"]
    end

    CPU --> RECORD

    subgraph RECORD["3 · Command Buffer Recording\n(commandBuffers[frameIndex])"]
        R1["vkResetCommandBuffer\nvkBeginCommandBuffer"] --> R2

        subgraph BARRIERS_IN["Image Layout Transitions (in)"]
            R2["vkCmdPipelineBarrier2\n• swapchain:  UNDEFINED → ATTACHMENT_OPTIMAL\n• depth:      UNDEFINED → ATTACHMENT_OPTIMAL"]
        end

        R2 --> R3

        subgraph RENDER["Dynamic Rendering Pass"]
            R3["vkCmdBeginRendering\n• color: swapchainImageViews[imageIndex]  clear(0,0,0,1)\n• depth: depthImageView  clear(1.0, 0)"] --> R4
            R4["vkCmdSetViewport / vkCmdSetScissor"] --> R5
            R5["vkCmdBindPipeline (GRAPHICS)"] --> R6
            R6["vkCmdBindDescriptorSets\n(descriptorSetTex — 3 textures)"] --> R7
            R7["vkCmdBindVertexBuffers (vBuffer, offset 0)\nvkCmdBindIndexBuffer (vBuffer, offset vBufSize)"] --> R8
            R8["vkCmdPushConstants\n← BDA of shaderDataBuffers[frameIndex]"] --> R9
            R9["vkCmdDrawIndexed\n(indexCount, instanceCount=3, 0, 0, 0)"] --> R10
            R10["vkCmdEndRendering"]
        end

        R10 --> R11

        subgraph BARRIERS_OUT["Image Layout Transitions (out)"]
            R11["vkCmdPipelineBarrier2\n• swapchain: ATTACHMENT_OPTIMAL → PRESENT_SRC_KHR"]
        end

        R11 --> R12["vkEndCommandBuffer"]
    end

    RECORD --> SUBMIT

    subgraph SUBMIT["4 · Submit & Present"]
        Q1["vkQueueSubmit\n• wait:   imageAcquiredSemaphores[frameIndex]\n• cmd:    commandBuffers[frameIndex]\n• signal: renderCompleteSemaphores[imageIndex]\n• fence:  fences[frameIndex]"] --> Q2
        Q2["frameIndex = (frameIndex + 1) % 2"] --> Q3
        Q3["vkQueuePresentKHR\n• wait: renderCompleteSemaphores[imageIndex]\n• image: imageIndex"]
    end

    SUBMIT --> EVENTS

    subgraph EVENTS["5 · Event Handling (SDL_PollEvent)"]
        E1{Event type?}
        E1 -->|SDL_EVENT_QUIT| E2["quit = true"]
        E1 -->|MOUSE_MOTION\nleft button| E3["Rotate objectRotations[selected]"]
        E1 -->|MOUSE_WHEEL| E4["Zoom camera\ncamPos.z ±= delta"]
        E1 -->|KEY + / -| E5["Cycle selected\nobject index (0–2)"]
        E1 -->|WINDOW_RESIZED| E6["updateSwapchain = true"]
    end

    EVENTS --> RESIZE_CHECK

    RESIZE_CHECK{updateSwapchain?} -->|No| NEXT_FRAME
    RESIZE_CHECK -->|Yes| RECREATE

    subgraph RECREATE["6 · Swapchain Recreation"]
        W1["vkDeviceWaitIdle"] --> W2
        W2["vkCreateSwapchainKHR\n(oldSwapchain)"] --> W3
        W3["Destroy old image views\nGet new images + create views"] --> W4
        W4["Recreate renderCompleteSemaphores\n(one per new swapchain image)"] --> W5
        W5["vkDestroySwapchainKHR (old)\nRecreate depth image + view\nwith new dimensions"]
    end

    RECREATE --> NEXT_FRAME

    NEXT_FRAME{quit?} -->|No| START
    NEXT_FRAME -->|Yes| DONE(["Exit Loop"])
```

---

## Frame-in-Flight Index Mapping

| Resource | Indexed by | Count |
|---|---|---|
| `commandBuffers` | `frameIndex` (0–1) | 2 |
| `fences` | `frameIndex` (0–1) | 2 |
| `imageAcquiredSemaphores` | `frameIndex` (0–1) | 2 |
| `shaderDataBuffers` | `frameIndex` (0–1) | 2 |
| `swapchainImages` / `Views` | `imageIndex` (dynamic) | N |
| `renderCompleteSemaphores` | `imageIndex` (dynamic) | N |
