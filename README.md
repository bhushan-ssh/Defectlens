# DefectLens

Visual defect inspection for manufacturing: give it an image of a part, and it
returns pass, fail or needs-review, and highlights where the defect is.

> **Status:** early development. Nothing is trained or benchmarked yet.

## Planned pipeline

1. **Image processing (OpenCV):** lighting correction, alignment, denoising and image-quality checks
2. **Anomaly detection (PyTorch):** trained only on defect-free parts
3. **Decision logic:** pass, fail or needs-review, with adjustable thresholds
4. **Review loop:** corrected mistakes feed the next training run

## Roadmap

- [ ] Dataset loader and evaluation script
- [ ] Classical OpenCV baseline
- [ ] Anomaly detection model, compared against the baseline
- [ ] ONNX export with latency measured on a 4 GB GTX 1650
- [ ] FastAPI service and dashboard
- [ ] Review loop and drift monitoring

## License

[MIT](LICENSE)
