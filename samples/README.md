# 실험 이미지 / Sample gallery

[한국어](../README.md) · [English](../README.en.md) · [CSV](records.csv) · [Prompts](../prompts.md)

각 행에서 사진, 뼈대, 생성 이미지를 열 수 있습니다. 같은 입력은 한 번만 저장했습니다. 대조군의 뼈대는 비교용이며 생성에는 사용하지 않았습니다.

Open each row to compare the input, skeleton and output. Repeated inputs share one file. The control lists a skeleton for comparison only.

| 실험 / Run | 사진 / Photo | 뼈대 / Skeleton | 결과 / Output | 크기 / Size |
|---|---|---|---|---|
| basic | [pose01](pose_01.png) | [18/18](skeleton_01.png) | [빨간 한복 / Red hanbok](generated/hanbok-red.png) | 768×1152 |
| basic | [pose02](pose_02.png) | [16/18](skeleton_02.png) | [흰 한복 / White hanbok](generated/hanbok-white.png) | 768×1152 |
| basic | [pose03](pose_03.png) | [18/18](skeleton_03.png) | [검은 한복 / Black hanbok](generated/hanbok-black.png) | 768×960 |
| exp0-noref | [pose03](pose_03.png) | [18/18](skeleton_03.png) | [참조 제외 / No reference](generated/hanbok-no-reference.png) | 768×960 |
| exp1-prompt1 | [pose01](pose_01.png) | [18/18](skeleton_01.png) | [우주비행사 / Astronaut](generated/astronaut.png) | 768×1152 |
| exp1-prompt2 | [pose01](pose_01.png) | [18/18](skeleton_01.png) | [요리사 / Chef](generated/chef.png) | 768×1152 |
| exp1-prompt3 | [pose01](pose_01.png) | [18/18](skeleton_01.png) | [기사 / Knight](generated/knight.png) | 768×1152 |
| exp2 | [pose01](pose_01.png) | [18/18](skeleton_01.png) | [무용수 1 / Dancer 1](output_01.png) | 768×1152 |
| exp2 | [pose02](pose_02.png) | [16/18](skeleton_02.png) | [무용수 2 / Dancer 2](output_02.png) | 768×1152 |
| exp2 | [pose03](pose_03.png) | [18/18](skeleton_03.png) | [무용수 3 / Dancer 3](output_03.png) | 768×960 |
| gradio | [pose04](pose_04.png) | [17/18](skeleton_04.png) | [Gradio 우주비행사 / Astronaut](output_04.png) | 768×1152 |

## 비교 이미지 / Comparisons

- [참조 유무 / With and without pose guidance](comparisons/reference.png)
- [같은 자세, 다른 프롬프트 / One pose, three prompts](comparisons/prompts.png)
- [같은 프롬프트, 다른 자세 / One prompt, three poses](comparisons/poses.png)

CSV의 파일 경로는 이 폴더를 기준으로 합니다. `photo_name`과 `original_result_file`은 실행 당시 이름입니다. 파일명의 시간은 UTC 기준입니다.

CSV paths are relative to this folder. The columns `photo_name` and `original_result_file` preserve the original names. Run IDs use UTC.
