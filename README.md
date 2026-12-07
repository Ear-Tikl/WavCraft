# WavCraft on EarTikl

This is our copy of [WavCraft by Jinhua Liang and collaborators](https://github.com/JinhuaLiang/WavCraft). A prompt can ask for something new or describe a change to a recording. WavCraft asks an LLM to write a short Python program, then runs it using tools for mixing, editing, synthesis, and more. It runs separately from the EarTikl player and MusicGen API.

```mermaid
flowchart LR
    Prompt["Instruction and optional audio"] --> Plan["LLM writes Python"]
    Plan --> Tools["DSP and local audio services"]
    Tools --> Mark["WavMark"]
    Mark --> Result["Output WAV"]
```

## Try it with the sample recording

Use Linux, Conda, FFmpeg, and a CUDA-capable GPU. [venvs/](venvs/) has separate environments for the CLI and model services, with different Python and CUDA pins. The [AudioCraft service](services/audiocraft_service.py) loads MusicGen Melody, AudioGen, and Bark. Install WavMark separately in the environment that runs the watermarking service. Give the services access to download their weights, or use an existing model cache.

Run from the repository root. The CLI hands filenames to the services, so they need access to the same files. In your local [config.json](config.json), remove the checked-in `api_key` and choose a GPT model you can access. The CLI reads `OPENAI_KEY` and uses it when the config omits the key.

Set the ports in the CLI and service shells.

```bash
export SERVICE_URL=127.0.0.1
export AUDIOCRAFT_SERVICE_PORT=8089
export WAVMARK_SERVICE_PORT=8093
```

In the AudioCraft environment, start `python services/audiocraft_service.py`. In a separate shell with the WavCraft environment, start `python services/wavmark_service.py`. Once the models are loaded, run the chat CLI from the WavCraft environment.

```bash
export OPENAI_KEY='<your-openai-api-key>'
python WavCraft-chat.py basic --full --chat
```

At the file prompt, enter `+assets/duck_quacking_in_water.wav`. Then enter `Add dog barking.` to ask for an edit. You can also leave the file prompt blank and ask it to generate something from scratch. Type `EXIT` to end the session. The files for each session live under `output/sessions/`, and the CLI prints the path to the resulting WAV.

Use an isolated local environment because [the pipeline](wavcraft/pipeline.py) executes the Python it receives from the model. The instructions above were checked against the source.

## Other ways into the code

| Path | What to know |
| --- | --- |
| [WavCraft.py](WavCraft.py) | One-shot CLI. The script currently parses arguments twice and rewrites them in the second pass. The chat CLI avoids that path. |
| [WavCraft model settings](wavcraft/configs.yaml) | Model choices for MusicGen and AudioGen, plus settings for speech and inpainting. |
| [AudioSep service](services/audiosep_service_v2.py) | Source separation. The [startup script](scripts/start_services.sh) starts both implementations on the same port. The first expects an external AudioSep checkout. The second needs the [pipeline’s helper imports](services/pipeline.py) and its [checkpoint paths](checkpoint/download.sh) resolved. |
| [Mistral support](wavcraft/mistral_api.py) | A local LLM option that loads its own Hugging Face weights in 8-bit mode. The chat CLI still checks for `OPENAI_KEY`. |

To inspect a WAV with WavMark running, use `PYTHONPATH=. python scripts/check_watermark.py --wav-path /path/to/audio.wav`.

## Credit

The [initial EarTikl README matches upstream](https://github.com/JinhuaLiang/WavCraft/blob/4bdbbbc42764c2aed8dd31b058cdb7da36151aad/README.md). Both copies carry the same [CC BY-NC-SA 4.0 licence](LICENSE). The upstream authors describe WavCraft as research software, disclaim responsibility for generated or edited audio, and ask users to keep watermarking enabled. The vendored [CLAP code retains OpenAI’s CLIP attribution](models/CLAP/open_clip/model.py). Model weights carry their own terms, including [AudioCraft’s CC BY-NC licence](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE_weights).

The original project acknowledges [WavJourney](https://github.com/Audio-AGI/WavJourney), [AudioCraft](https://github.com/facebookresearch/audiocraft), [AudioSep](https://github.com/Audio-AGI/AudioSep), [AudioSR](https://github.com/haoheliu/versatile_audio_super_resolution), [AudioLDM](https://github.com/haoheliu/AudioLDM), and [WavMark](https://github.com/wavmark/wavmark). If you use this work, cite [WavCraft: Audio Editing and Generation with Large Language Models](https://arxiv.org/abs/2403.09527).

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
