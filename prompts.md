# 실험 프롬프트 / Experiment prompts

[한국어](README.md) · [English](README.en.md) · [CSV](samples/records.csv)

모든 실행에서 Seed 42, Steps 4, CFG 1.0, Euler / simple을 사용했습니다. 아래 문장은 CSV의 `prompt` 열과 같습니다. 참조를 켜면 공통 지시문과 공백 하나를 앞에 붙입니다. 실제 전체 입력은 `full_prompt`에서 확인할 수 있습니다.

All runs used seed 42, 4 steps, CFG 1.0 and Euler / simple. For runs with a reference, the notebook prepends the instruction below and a single space to the user prompt. See `full_prompt` in the CSV for the complete input.

## 공통 지시문 / Pose instruction

Follow the exact body pose of the colored stick figure in image 1, including the position of the head, arms and legs. Replace the stick figure with a real person. Do not draw any colored lines or dots, and do not keep the black background.

## 기본 생성과 대조 실험 / Baselines and control

- [basic / pose01](samples/generated/hanbok-red.png)

  A photorealistic full-body photo of a young woman in a red hanbok, in a traditional Korean palace courtyard, soft morning light

- [basic / pose02](samples/generated/hanbok-white.png)

  A photorealistic full-body photo of a young woman in a white hanbok, in a traditional Korean palace courtyard, soft morning light

- [basic / pose03](samples/generated/hanbok-black.png)

  A photorealistic full-body photo of a young man in a black hanbok, in a traditional Korean palace courtyard, soft morning light

- [exp0-noref / pose03](samples/generated/hanbok-no-reference.png) (뼈대와 지시문 모두 제외 / no skeleton or pose instruction)

  A photorealistic full-body photo of a young man in a black hanbok, in a traditional Korean palace courtyard, soft morning light

## 인물과 화풍 변경 / Prompt variations

- [exp1-prompt1 / pose01](samples/generated/astronaut.png)

  A photorealistic full-body photo of an astronaut in a white space suit on the surface of the moon

- [exp1-prompt2 / pose01](samples/generated/chef.png)

  A photorealistic full-body photo of a chef in a white uniform in a bright restaurant kitchen

- [exp1-prompt3 / pose01](samples/generated/knight.png)

  A watercolor illustration of a full-body knight in silver armor in a green forest

## 무용수 자세 변경 / Dancer poses

- [exp2 / pose01](samples/output_01.png)

  A photorealistic full-body photo of a dancer in a simple black outfit on a wooden stage, warm spotlight

- [exp2 / pose02](samples/output_02.png)

  A photorealistic full-body photo of a dancer in a simple black outfit on a wooden stage, warm spotlight

- [exp2 / pose03](samples/output_03.png)

  A photorealistic full-body photo of a dancer in a simple black outfit on a wooden stage, warm spotlight

## Gradio에서 추가 생성 / Extra Gradio run

- [gradio / pose04](samples/output_04.png)

  A photorealistic full-body photo of an astronaut in a white space suit on the surface of the moon
