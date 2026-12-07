# WavCraft on EarTikl

This repository contains a downstream copy of [Jinhua Liang and collaborators' WavCraft](https://github.com/JinhuaLiang/WavCraft), an LLM-driven system for audio editing and generation. The prompt and any reference audio go into a local session. The pipeline asks an LLM to write Python that calls DSP functions and local model services, then executes that Python and watermarks the output. It runs independently of the EarTikl player, Spring catalog, and MusicGen HTTP API. See [wavcraft/pipeline.py](wavcraft/pipeline.py), [wavcraft/apis.py](wavcraft/apis.py), and the [upstream research paper](https://arxiv.org/abs/2403.09527).

GitHub marks this repository as a non-fork. The initial EarTikl snapshot shares the upstream licence, overview asset, prompt template, and chat CLI. Its first README also matches an [upstream README revision](https://github.com/JinhuaLiang/WavCraft/blob/4bdbbbc42764c2aed8dd31b058cdb7da36151aad/README.md). This copy adds configuration and a second AudioSep service with vendored model code. The repository does not contain EarTikl-specific benchmark results or a deployment workflow.

## Runtime and entry points

| Entry point | What it does |
| --- | --- |
| [WavCraft-chat.py](WavCraft-chat.py) | Interactive CLI. The `basic` and `inspiration` modes send prompts to the LLM pipeline with `--full`. Session files are under `output/sessions/`. |
| [WavCraft.py](WavCraft.py) | One-shot CLI source. The checked-in file has two argument parsers and rewrites `sys.argv` in its final block. It can fail after processing the requested job. |
| [services/audiocraft_service.py](services/audiocraft_service.py) | Loads AudioGen, MusicGen, and Bark at startup. The [model config](wavcraft/configs.yaml) selects `facebook/musicgen-melody` for text-to-music, with optional melody conditioning, and `facebook/audiogen-medium` for sound effects. |
| [services/](services/) | Other local services for WavMark watermarking, AudioSep separation, AudioSR upsampling, and AudioLDM inpainting. |

## Reproduction notes

Use a Linux shell, Conda, FFmpeg, and a CUDA-capable NVIDIA GPU with enough memory for the models you start. [venvs/](venvs/) has different Python, PyTorch, and CUDA pins for each service. The standalone [.python-version](.python-version) does not define the combined environment. The weights are downloaded by the corresponding model libraries or, for AudioSep, referenced in [checkpoint/download.sh](checkpoint/download.sh).

The [setup script](scripts/setup_envs.sh) only enables creation of the WavCraft and AudioSep environments. It can remove and recreate an environment on failure. The [all-services launcher](scripts/start_services.sh) starts two AudioSep implementations on the same port. The first one imports `ss_pipeline` from an absent external checkout. The [second implementation](services/audiosep_service_v2.py) references parent-relative checkpoint and config paths, and its [pipeline helper](services/pipeline.py) imports `utils` helpers absent from this checkout. Separation needs those pieces resolved before it can run.

For a text-generation run, use separate WavCraft and AudioCraft environments from their YAML files and review the platform pins. Install the WavMark package in the environment serving WavMark. Run from the repository root on a shared filesystem because service calls pass filenames. The dependencies and servers below are documented from inspection.

1. Set your own `OPENAI_KEY` in the shell. Use a local [config.json](config.json) with the `api_key` field omitted so the OpenAI client falls back to the environment. Set its `model` to an available GPT model. The CLI checks `OPENAI_KEY` even if configured for a local Mistral model. Mistral also requires its Hugging Face weights and the 8-bit `bitsandbytes` setup in [wavcraft/mistral_api.py](wavcraft/mistral_api.py). Set a Hugging Face credential through the model library when your chosen model requires it.
2. Set these variables in the shells running the CLI and local services.

   ```bash
   export OPENAI_KEY='<your-openai-api-key>'
   export SERVICE_URL=127.0.0.1
   export AUDIOCRAFT_SERVICE_PORT=8089
   export WAVMARK_SERVICE_PORT=8093
   ```

3. Start `python services/audiocraft_service.py` in the AudioCraft environment and `python services/wavmark_service.py` in the WavCraft environment. Wait until both services have loaded their models. Start the other services only for edits that need them.
4. In the WavCraft environment, run `python WavCraft-chat.py --help` to check the CLI or use the interactive command below. Leave the file prompt blank for text-only generation. For an editing example, enter `+assets/duck_quacking_in_water.wav` and then `Add dog barking.`. Enter `EXIT` to finish.

   ```bash
   python WavCraft-chat.py basic --full --chat
   ```

With WavMark running, check a local result using `PYTHONPATH=. python scripts/check_watermark.py --wav-path /path/to/audio.wav`. WavCraft executes LLM-generated Python locally. Use an isolated research environment with sample audio. The startup and model execution steps were inspected only.

## Licence, acknowledgments, and citation

The repository's [LICENSE](LICENSE) is Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International and matches upstream. The upstream README specifies research use, disclaims responsibility for audio generated or edited by the system, and requires users to keep watermarking enabled. Upstream model and vendored-code terms apply separately. For example, [AudioCraft's weights](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE_weights) use CC BY-NC 4.0, and files such as [models/CLAP/open_clip/model.py](models/CLAP/open_clip/model.py) retain OpenAI CLIP MIT attribution.

The original project acknowledges [WavJourney](https://github.com/Audio-AGI/WavJourney), [AudioCraft](https://github.com/facebookresearch/audiocraft), [AudioSep](https://github.com/Audio-AGI/AudioSep), [AudioSR](https://github.com/haoheliu/versatile_audio_super_resolution), [AudioLDM](https://github.com/haoheliu/AudioLDM), and [WavMark](https://github.com/wavmark/wavmark).

```bibtex
@misc{liang2024wavcraft,
  title={WavCraft: Audio Editing and Generation with Large Language Models},
  author={Jinhua Liang and Huan Zhang and Haohe Liu and Yin Cao and Qiuqiang Kong and Xubo Liu and Wenwu Wang and Mark D. Plumbley and Huy Phan and Emmanouil Benetos},
  year={2024},
  eprint={2403.09527},
  archivePrefix={arXiv},
  primaryClass={eess.AS}
}
```
