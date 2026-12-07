# korean-finance-bench

This is an open benchmark for Korean financial language and knowledge. Korean finance has almost no public evaluation set, so I am building one here.

## Scope

The questions cover topic areas from Korean finance certifications in investment management and financial planning. That includes securities and markets, derivatives, portfolio management, tax, insurance, retirement planning, and Korean financial regulation.

I do not copy past exam questions. Every question is newly written.

## Rules

I write and check every question and answer key myself. I do not use outputs of commercial model APIs, including Grok, to create this dataset or to train models. That follows the providers' usage policies. Models are only evaluated on the benchmark.

## Evaluation

I plan to run several open models and API models (for example Grok via the xAI API) and publish a comparison table. There are no results yet.

## Question format

Items are stored as JSONL in `data/`. Each line is one JSON object with these fields:

- `id`
- `category`
- `difficulty` (1–3)
- `question`
- `choices` (four options), or `null` for a short-answer item
- `answer`
- `explanation`
- `source_note` (the law, regulation, or concept the item refers to, written by the maintainer)
- `written_by`
- `reviewed`

The record below is a format illustration only. The angle-bracket strings are placeholders, not a real question or answer.

```json
{
  "id": "<id>",
  "category": "<category>",
  "difficulty": 1,
  "question": "<question text>",
  "choices": ["<A>", "<B>", "<C>", "<D>"],
  "answer": "<A>",
  "explanation": "<explanation>",
  "source_note": "<law, regulation, or concept referenced>",
  "written_by": "<handle>",
  "reviewed": false
}
```

More detail is in [`data/README.md`](data/README.md).

## Roadmap

- v0.1: a seed set across categories, with human-checked answers
- v0.2: evaluation scripts and a first comparison table
- later: a small Korean finance model trained only on public, license-compatible data (never on API model outputs), and a reproducible training guide for a single 12GB GPU

## Status

This project is early and still in progress. I will welcome contributions later.

## License

The code in this repository is under the MIT License. See [LICENSE](LICENSE). The question data, once published, will be under Creative Commons Attribution 4.0 International (CC BY 4.0).

---

# 한국어

한국어 금융 언어와 지식을 위한 공개 벤치마크입니다. 이 분야에는 공개된 평가 세트가 거의 없어서, 여기서 하나를 만들고 있습니다.

## 범위

문항은 한국 금융 자격 시험의 주제 범위를 다룹니다. 투자자산운용과 재무설계 쪽이며, 예를 들면 증권과 시장, 파생상품, 포트폴리오 운용, 세금, 보험, 은퇴 설계, 한국 금융 규제입니다.

기출문제를 그대로 옮기지 않습니다. 모든 문항은 새로 작성합니다.

## 규칙

모든 문항과 정답은 제가 직접 쓰고 확인합니다. 데이터셋을 만들거나 모델을 학습할 때 Grok을 포함한 상용 모델 API의 출력은 쓰지 않습니다. 각 제공자의 이용 정책에 맞추기 위해서입니다. 모델은 이 벤치마크에서 평가만 합니다.

## 평가

여러 공개 모델과 API 모델(예: xAI API로 호출하는 Grok)을 돌려 비교표를 공개할 예정입니다. 아직 결과는 없습니다.

## 문항 형식

문항은 `data/` 아래 JSONL로 저장합니다. 한 줄이 문항 하나이고, 필드는 위의 영어 설명과 같습니다. 아래 기록은 형식 예시일 뿐이며, 꺾쇠 안은 자리 표시입니다. 실제 문항이나 정답이 아닙니다.

```json
{
  "id": "<id>",
  "category": "<category>",
  "difficulty": 1,
  "question": "<question text>",
  "choices": ["<A>", "<B>", "<C>", "<D>"],
  "answer": "<A>",
  "explanation": "<explanation>",
  "source_note": "<law, regulation, or concept referenced>",
  "written_by": "<handle>",
  "reviewed": false
}
```

자세한 설명은 [`data/README.md`](data/README.md)에 있습니다.

## 계획

- v0.1: 범주별로 모은 시드 세트. 정답은 사람이 확인합니다.
- v0.2: 평가 스크립트와 첫 비교표
- 이후: 공개되어 있고 라이선스가 맞는 데이터만으로 학습한 작은 한국어 금융 모델(API 모델 출력은 쓰지 않음), 그리고 12GB GPU 한 장으로 재현 가능한 학습 가이드

## 상태

아직 초기 단계이고 작업 중입니다. 기여 안내는 나중에 열 예정입니다.

## 라이선스

이 저장소의 코드는 MIT License입니다. [LICENSE](LICENSE)를 보세요. 문항 데이터는 공개될 때 Creative Commons Attribution 4.0 International (CC BY 4.0)로 배포합니다.
