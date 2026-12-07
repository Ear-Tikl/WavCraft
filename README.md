# WavCraft on EarTikl

This is our copy of [WavCraft by Jinhua Liang and collaborators](https://github.com/JinhuaLiang/WavCraft). Give it an instruction and optional audio, and an LLM writes a short Python program to create or edit the sound. This experiment runs separately from the EarTikl web player and MusicGen API.

```mermaid
flowchart LR
    Prompt["Instruction and optional audio"] --> Plan["LLM writes Python"]
    Plan --> Tools["DSP functions and local audio models"]
    Tools --> Mark["WavMark"]
    Mark --> Result["Output WAV"]
```

## Try the chat CLI

Start with Linux, Conda, FFmpeg, and a CUDA-capable GPU. [venvs/](venvs/) has separate environments for the CLI and model services. [The AudioCraft service](services/audiocraft_service.py) loads MusicGen Melody, AudioGen, and Bark. WavMark needs its own package and weights. The model services need network access on the first run to fetch weights unless the files are already cached.

In a local copy of `config.json`, omit the checked-in `api_key` so the CLI reads your own `OPENAI_KEY`. For text-to-music, set `SERVICE_URL=127.0.0.1`, `AUDIOCRAFT_SERVICE_PORT=8089`, and `WAVMARK_SERVICE_PORT=8093` in the CLI and service shells. From the repo root, start `python services/audiocraft_service.py` in the AudioCraft environment and `python services/wavmark_service.py` in the WavCraft environment.

```bash
export OPENAI_KEY='<your-openai-api-key>'
python WavCraft-chat.py basic --full --chat
```

Leave the file prompt blank for text-only generation. To try an edit, enter `+assets/duck_quacking_in_water.wav`, then enter `Add dog barking.` Use `EXIT` to end the session. Session files live under `output/sessions/` and the CLI prints the path to the resulting WAV. Run locally in an isolated environment because [the pipeline](wavcraft/pipeline.py) executes the Python it receives from the model.

The run steps are from inspection. The [one-shot CLI](WavCraft.py) parses arguments twice, and the [startup script](scripts/start_services.sh) points two AudioSep services at the same port. The [second separator](services/audiosep_service_v2.py) also needs its helper imports and [checkpoint paths](checkpoint/download.sh) sorted out. The optional [Mistral path](wavcraft/mistral_api.py) downloads its own weights and uses 8-bit quantization.

## Credit

The [initial README matches upstream](https://github.com/JinhuaLiang/WavCraft/blob/4bdbbbc42764c2aed8dd31b058cdb7da36151aad/README.md), and both copies carry the same [CC BY-NC-SA 4.0 licence](LICENSE). WavCraft is for research use. Its authors disclaim responsibility for generated or edited audio and require keeping watermarking enabled. The vendored [CLAP code retains OpenAI’s CLIP attribution](models/CLAP/open_clip/model.py). Model weights have their own terms, including [AudioCraft’s CC BY-NC licence](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE_weights).

WavCraft’s authors acknowledge [WavJourney](https://github.com/Audio-AGI/WavJourney), [AudioCraft](https://github.com/facebookresearch/audiocraft), [AudioSep](https://github.com/Audio-AGI/AudioSep), [AudioSR](https://github.com/haoheliu/versatile_audio_super_resolution), [AudioLDM](https://github.com/haoheliu/AudioLDM), and [WavMark](https://github.com/wavmark/wavmark). If you use this work, cite [WavCraft: Audio Editing and Generation with Large Language Models](https://arxiv.org/abs/2403.09527).

<details>
<summary>BibTeX</summary>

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

</details>
