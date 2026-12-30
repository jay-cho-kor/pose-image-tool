# Pose Image Tool

[한국어](README.md)

> This Google Colab notebook extracts a person's pose with OpenPose and uses the skeleton as a visual reference for FLUX.2-klein 4B.

**Can a picture convey a pose without a written description of the movement?** I used one skeleton to generate an astronaut, a chef and a knight. All three stood with their feet apart and one arm raised. The angle of the arms and what the characters held varied.

![From left to right, the reference photo, skeleton, astronaut on the moon, chef in a kitchen and watercolor knight in a forest](samples/comparisons/prompts.png)

[Tutorial notebook](pose_tool.ipynb) · [All results](samples/README.md) · [Prompts](prompts.md) · [Run log](samples/records.csv)

## Results at a glance

The Colab run on a Tesla T4 produced **11 images** on December 31, 2026 (Korea time). These comprise three baseline images, one control, three images in each of two experiments and one additional Gradio run.

| Experiment | Held constant | Changed | Observation |
|---|---|---|---|
| 1. One pose, three prompts | Skeleton from the first photo | Character, setting and medium | The chef came closest to the arm and leg positions. |
| 2. One prompt, three poses | A dancer in black on a wooden stage | Reference photo and skeleton | The third result captured the lean and the bent leg most closely. |
| 0. With and without guidance | Description of a man in black hanbok in a palace courtyard | Skeleton and pose instruction together | The man leaned with guidance and stood upright without it. |

All runs used seed 42. The notebook records **visual ratings** for pose similarity. A score of 5 means a close match, 3 a partial match and 1 a different pose.

## Experiment 1. How much of the pose survives a change of character?

The prompts described the subjects and settings without specifying limb positions. Compare the arms and legs in the first image above.

| Output | Pose match | Observation |
|---|---:|---|
| [Astronaut](samples/generated/astronaut.png) | 4/5 | The stance stayed wide, but the arm crossing the chest angled down. |
| [Chef](samples/generated/chef.png) | 5/5 | The raised front arm and lower back arm closely matched the skeleton. |
| [Watercolor knight](samples/generated/knight.png) | 4/5 | The knight held a long staff in both hands even though the prompt never mentioned one. |

## Experiment 2. How does changing the skeleton affect the same dancer prompt?

Each row shows the photo, skeleton and generated dancer. In the middle row, a jump became a kneeling pose.

![Three reference poses and corresponding images of a dancer in black](samples/comparisons/poses.png)

| Reference | Joints detected | Pose match | Observation |
|---|---:|---:|---|
| [pose01](samples/output_01.png) | 18/18 | 4/5 | The torso and legs matched, but the dancer raised the opposite arm. |
| [pose02](samples/output_02.png) | 16/18 | 3/5 | The dancer leaned back but brought one arm toward the face. An extra foot appeared in the background. |
| [pose03](samples/output_03.png) | 18/18 | 5/5 | The torso angle, outstretched arms and bent rear leg all matched closely. |

## Control. What changes when the model sees no skeleton?

![Third skeleton, man in black hanbok with pose guidance, and the same prompt without pose guidance](samples/comparisons/reference.png)

The guided image scored **4/5**. The man leaned, but the raised foot touched the ground. Without guidance, he stood upright with both arms down and scored **1/5**. Removing the skeleton and the instruction together prevents us from isolating their individual effects.

## How to run

Download [pose_tool.ipynb](pose_tool.ipynb), upload it to [Google Colab](https://colab.research.google.com/) via **File → Upload notebook**, and select a T4 GPU runtime.

> **Run only steps 1–6 together. Stop before the file picker. From step 7 onward, run one cell at a time.** Wait for each cell to finish and check its output before continuing. Avoid “Run all”.

1. **Steps 1–6.** Check the GPU and prepare ComfyUI, the models and OpenPose. The three generation model files total about 11 GB.
2. **Step 7.** Run the upload cell by itself. Select 1–5 full-body photos and wait for the upload to finish. To follow the recorded examples, use [photo 1](samples/pose_01.png), [photo 2](samples/pose_02.png) and [photo 3](samples/pose_03.png) in that order.
3. **Step 7-1, then step 8.** Run the next cell manually to check the photo order. Run step 8 separately and inspect each skeleton.
4. **Steps 9–12.** Run each cell separately. Choose a prompt and seed in step 12. The default `POSE_NUMBER = 1` selects the first photo. Choose 3 for the recorded black hanbok control with the third photo.
5. **Step 13 and experiments.** Save the first result, then run experiments 0, 1 and 2 individually. Experiment 1 uses the first photo. Experiment 2 requires at least two.
6. **Steps 14 and 15.** The Gradio interface in step 14 is optional. Anyone with the temporary link can open it. Run step 15 separately to download the ZIP before the session ends.

In VS Code, select a Colab GPU kernel. Check the environment shown in step 2 and follow the same one-cell-at-a-time procedure from step 7. Use the ZIP button in Gradio to download the results.

## How it works

OpenPose runs on the CPU and saves the detected joints as a skeleton PNG. ComfyUI loads the image with `LoadImage`, encodes it with `VAEEncode` and adds it to the text conditioning with `ReferenceLatent`. The skeleton guides the model without locking joint positions. The notebook uses neither ControlNet nor LoRA.

| Component | Recorded configuration |
|---|---|
| GPU and PyTorch | Tesla T4, 15.64 GB / 2.14.1+cu130 |
| Model | [FLUX.2-klein 4B GGUF](https://huggingface.co/unsloth/FLUX.2-klein-4B-GGUF), `Q4_K_M` |
| Text encoder and VAE | `qwen_3_4b.safetensors`, `flux2-vae.safetensors` |
| Sampling | 4 steps, CFG 1.0, Euler / simple, 768×1152 or 768×960 |
| Tools | [ComfyUI commit used for this run](https://github.com/comfyanonymous/ComfyUI/commit/b1236404b5548be324833da7504bf4152eface82), [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) |

## Repository contents

| File | Contents |
|---|---|
| [pose_tool.ipynb](pose_tool.ipynb) | Korean tutorial, executable cells and observations in the final Markdown cell |
| [samples/](samples/README.md) | Four photos, four skeletons, eleven outputs, three comparison sheets and a run log |
| [prompts.md](prompts.md) | User prompts for all eleven runs and the shared pose instruction |

## Limitations and next steps

- Each condition has one output. The two photos with all 18 joints detected scored higher in the dancer experiment, but pose complexity and aspect ratio also varied. Joint count alone cannot explain the difference.
- A follow-up could vary the skeleton and instruction independently, then repeat each condition across several seeds to check arm and leg placement.
- If memory runs low, set `SHORT_SIDE = 512` in step 2. To use the recorded ComfyUI version, set `COMFY_COMMIT` in step 3 to the linked commit. The default uses the latest version.

## Sources and reuse

The notebook extends the [course notebook for FLUX.2-klein 4B](https://colab.research.google.com/drive/1axPf8sqixd2uksu-6_ZMFdpuU_fWfEPS?usp=sharing) with pose extraction and comparison experiments. The photos and outputs document a class project. Check the photo permissions and consent of the people depicted before reusing or sharing them.
