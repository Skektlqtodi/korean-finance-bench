# data/

Benchmark items will live in this folder as JSONL. Each line is one JSON object. There are no question files here yet.

## Fields

- `id`: stable string id for the item
- `category`: topic area (for example securities and markets, derivatives, portfolio management, tax, insurance, retirement planning, or Korean financial regulation)
- `difficulty`: integer from 1 to 3 (1 = easier, 3 = harder)
- `question`: the question text
- `choices`: an array of four option strings for a multiple-choice item, or `null` for a short-answer item
- `answer`: the correct option or the short-answer key
- `explanation`: a short reason for the answer, written by the maintainer
- `source_note`: the law, regulation, or concept the item refers to, written by the maintainer (not a copied exam citation)
- `written_by`: who wrote the item
- `reviewed`: whether a human maintainer has checked the item (`true` or `false`)

## Format illustration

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

A short-answer item uses `"choices": null` and puts the expected answer in `answer`.

## Rules for this folder

Every question and answer key is written and checked by a human maintainer. Outputs of commercial model APIs, including Grok, are not used to create these items. Do not add past exam questions or copied exam wording.

Question data, once published, will be under Creative Commons Attribution 4.0 International (CC BY 4.0).

---

# 한국어

이 폴더에는 벤치마크 문항을 JSONL로 둡니다. 한 줄이 문항 하나인 JSON 객체입니다. 아직 문항 파일은 없습니다.

필드는 위의 영어 설명과 같습니다. 아래 기록은 형식 예시일 뿐이며, 꺾쇠 안은 자리 표시입니다. 실제 문항이나 정답이 아닙니다.

단답형은 `"choices": null`이고, 정답은 `answer`에 둡니다.

모든 문항과 정답은 사람이 직접 쓰고 확인합니다. Grok을 포함한 상용 모델 API의 출력으로 문항을 만들지 않습니다. 기출문제나 시험 문구를 그대로 넣지 않습니다.

문항 데이터는 공개될 때 CC BY 4.0으로 배포합니다.
