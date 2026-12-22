# 🫏 RuC

**Grammar-driven benchmark generator for agentic and non-agentic RTL code completion.**

📄 [Paper](https://arxiv.org/abs/2604.27780) · 🤗 [Datasets](https://huggingface.co/datasets/HPAI-BSC/RuC-datasets)

RuC turns your own Verilog/SystemVerilog designs into code-completion benchmarks. It
parses the sources with the HDL grammar, removes regions that match the rules you choose
(an `assign`, a `case`, a module instantiation, ...), asks a model to write them back,
and scores each answer on:

- **STX**: the completed design still compiles.
- **EQV**: it is formally equivalent to the original (proven with Yosys).

Two kinds of benchmark can be generated from the same sources:

- **Single-shot**: one hole per task, given to the model as a FIM or chat prompt.
- **Agentic**: a whole project with one or more holes. An agent (OpenCode) works in a
  real copy of the project and can run the simulators.

## Setup

RuC runs on a SLURM cluster with Singularity, serving open-weight models with vLLM.
You need three images:

| Image | Contains |
|---|---|
| inference | vLLM |
| evaluation | Python + `antlr4-python3-runtime`, Yosys ([yosys-slang](https://github.com/povik/yosys-slang) for SV), Verilator or Icarus Verilog |
| agentic | built from `slurm/inference/agentic/ruc-sim-opencode.def` (agentic only) |

For agentic benchmarks, also build the agentic image and the patched Harbor (needs internet):

```bash
cd slurm/inference/agentic && ./fetch_vendor.sh
singularity build --fakeroot ruc-sim-opencode.sif ruc-sim-opencode.def && cd -
third_party/harbor/setup_harbor.sh
```

Then fill in `configs/ruc.yml` (paths, HDL, models), `configs/slurm.yml` (account,
partitions), and the `<...>` placeholders in the slurm scripts you use. Grammar rules and
prompts live in `configs/rules.py` and `configs/prompts.py`.

## Single-shot

Input: one folder per design with a single flattened file named after its top module
(`<dataset>/<design>/<top>.sv`).

```bash
python3 src/run.py --model <model> --max_tasks <n> [--fnc] --benchmark   # generate
python3 src/run.py --model <model> --prompt chat --inference             # run (or --prompt fim)
python3 src/run.py --model <model> --prompt chat --evaluate              # score
```

`--fnc` keeps only holes whose removal changes the design's behavior (slower). For models
that need several nodes, use `sbatch slurm/inference/large/<model>.sh` for inference.

## Agentic

Input: one folder per project with its real source tree. Folders starting with `_` (e.g.
`_lib/`) are skipped and can hold shared code.

```bash
# once per dataset: write project manifests and resolve external dependencies
python3 -c "from benchmark.project_manifest import generate_manifests; generate_manifests('<dataset>', 'sv')"
python3 -m benchmark.dependency_resolver --dataset_path <dataset> --hdl sv --search_path <repo> --write

python3 src/run.py --model <model> --agentic --self --evaluate                     # sanity-check the dataset
python3 src/run.py --model <model> --max_tasks <n> [--fnc] --agentic --benchmark   # generate
sbatch slurm/inference/agentic/<model>.sh                                          # run
python3 src/run.py --model <model> --agentic --evaluate                            # score
```

Each task is a [Harbor](https://github.com/harbor-framework/harbor) task; the task shape
(holes per task, files, rules) is set in the `agentic` block of `configs/ruc.yml`.

## Notes

- Relaunching inference resumes it, skipping finished tasks.
- Equivalence checks that time out count as a pass unless `timeout_is_pass: False`.
- For new models, adapt the vLLM flags (parallelism, parsers, context length) from the
  scripts in `slurm/`.

## Citation

```
@misc{domingo2026ruchdlagnosticrulecompletion,
      title={RuC: HDL-Agnostic Rule Completion Benchmark Generation}, 
      author={Arnau Ayguadé Domingo and Miquel Alberti-Binimelis and Cristian Gutierrez-Gomez and Emanuele Parisi and Razine Moundir Ghorab and Miquel Moreto and Gokcen Kestor and Dario Garcia-Gasulla},
      year={2026},
      eprint={2604.27780},
      archivePrefix={arXiv},
      primaryClass={cs.AR},
      url={https://arxiv.org/abs/2604.27780}, 
}
```
