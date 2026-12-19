# Usage

## Installed

Select a model for disk size, parameter count and quantisation. Loaded lists active models with per-model VRAM where available. Compare Inference in tokens per second with Tokens 1h and recent load counts.

## Missing GPU temperature

The inventory and GPU exporters supply separate series. Check DCGM_FI_DEV_GPU_TEMP in Prometheus. A missing sample does not establish that the GPU is idle.

## Navigation

| Action | Touch | Buttons |
| --- | --- | --- |
| Scroll | Swipe vertically | UP or DOWN |
| Open | Tap a row | START |
| Return | Swipe right | BACK |
| Refresh | Tap the list footer | Hold UP and select Refresh |

Hold UP on a row and choose **Pin / unpin**. At the top level, hold UP and select **Favourites** to find pinned rows. On readings with history, choose a graph covering one hour, 24 hours or seven days.
