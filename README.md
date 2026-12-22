### Systems, ML kernels, and verified libraries

I work on low-level performance and machine learning runtimes, and build small runnable libraries and lessons while exploring new languages.

**Recent focus**
- Inference kernels, quantization, and deterministic execution across CPU and GPU backends (recent contributions and open PRs in [ONNX Runtime](https://github.com/microsoft/onnxruntime), [XNNPACK](https://github.com/google/XNNPACK), and [Garnet](https://github.com/microsoft/garnet)).
- Independent Apache-2.0 libraries for [Rattle](https://github.com/anthropics/rattle), focused on practical data workflows with AnTT proofs on selected core operations:
  - [rattle-dataframe](https://github.com/alexvresearch/rattle-dataframe) — typed and columnar DataFrames (CSV, JSON Lines, Arrow IPC, Parquet, lazy queries, joins, time windows)
  - [rattle-parallel](https://github.com/alexvresearch/rattle-parallel) — reusable CPU worker pools, ordered pipelines, reductions, search, and stable sorting
  - [rattle-machine-learning](https://github.com/alexvresearch/rattle-machine-learning) — classical ML workflows (linear models, ridge, k-NN, trees, random forests, k-means, pipelines, persistence)

**Hands-on lessons & demos**
Small, single-concept examples: [rattle-demo](https://github.com/alexvresearch/rattle-demo) · [rust-demo](https://github.com/alexvresearch/rust-demo) · [pytorch-demo](https://github.com/alexvresearch/pytorch-demo) · [numpy-demo](https://github.com/alexvresearch/numpy-demo) · [typescript-demo](https://github.com/alexvresearch/typescript-demo)
