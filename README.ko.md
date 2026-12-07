# Critique Loop (한국어 안내)

> **AI 코딩·문서 에이전트를 위한 맥락 격리 기반 작성자/비판자 품질 루프 스킬.**
> 기계 판정 우선, 반려 원장(Rejection Ledger) 기반 적대적 검수, 정체 시 자동 롤백과 전략 전환, 동일 지적 3회 시 인간 에스컬레이션을 표준 `SKILL.md` 형식으로 제공합니다.

[English README](./README.md)

---

## 왜 Critique Loop인가?

일반적인 에이전트 셀프 리뷰가 자주 실패하는 이유는 구조적입니다.

1. **맥락 오염**: 초안을 쓴 대화가 그대로 남아 있으면, 자기 의도를 합리화하며 결함을 넘깁니다.
2. **모호한 피드백**: "전반적으로 좀 더 깔끔하면 좋겠습니다" 같은 위치 없는 지적은 검증도 수정도 불가능합니다.
3. **고치다 나빠지는 회귀**: 한 군데를 고치다 새 결함을 만들고도 그대로 최종본으로 내보냅니다.
4. **요구사항 축소**: 비평 점수를 높이려고 사용자의 원래 요구를 슬쩍 깎아냅니다.

**Critique Loop**는 작성자와 비판자를 철저히 분리합니다. **작성자는 자기 완료를 선언할 수 없고, 비판자는 산출물을 직접 수정할 수 없습니다.**

---

## 두 가지 모드

| 구분 | `critique-loop` (기본) | `critique-loop-goal` (골 방식) |
| --- | --- | --- |
| **적합한 작업** | 일반 PR, 기획안, 문서, 일상 산출물 | 중요 설계서, 장기 자율 실행, 무결함 목표 작업 |
| **종료 조건** | 확정 위반(`확인`) 0건 **또는** 2회 연속 정체 | 확정 위반(`확인`) 0건까지 반복 |
| **정체 시 동작** | 직전 정상본으로 롤백 후 2회 연속 정체 시 중단 (`draft` 원장은 1회) | 직전 정상본으로 롤백 후 **수정 전략 전환** (원문 복귀 → 전체 일괄 수정 → 구조 재설계 → 범위 표시) |
| **사용자 에스컬레이션** | 정체 중단 시 남은 위반 목록 보고 | **같은 지적이 3회 확인될 때만** 선택지와 함께 사용자에게 질문 |

---

## 빠른 시작

```bash
git clone https://github.com/cnfcpr2-max/critique-loop.git

# 한국어 스킬 설치 (~/.agents/skills)
mkdir -p ~/.agents/skills
cp -r critique-loop/skills-ko/critique-loop ~/.agents/skills/
cp -r critique-loop/skills-ko/critique-loop-goal ~/.agents/skills/

# 프로젝트에 반려 원장 템플릿 복사
cp critique-loop/examples/rejection-ledger.example.md ./rejection-ledger.md
```

사용 예시:

```text
이 PR에 $critique-loop 돌려줘 (원장: ./rejection-ledger.md)
```

```text
설계 초안 작성하고 위반 0 될 때까지 $critique-loop-goal 돌려줘
```

---

## 라이선스

MIT License — **Curlyman**
