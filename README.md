# 無障礙學習材料對等維護 Accessible Learning Materials

維護教材嘅無障礙版本並核對學習目標對等，大字、朗讀、低刺激、SEN 多版本唔走樣；適用於學習 App、教材同學習筆記。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 維護教材嘅無障礙版本並核對學習目標對等，大字、朗讀、低刺激、SEN 多版本唔走樣；適用於學習 App、教材同學習筆記。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/accessible_learning_materials/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我將呢課做大字版同朗讀版，核對學習目標同原版對等。」
- 「Check whether this simplified worksheet still teaches the same concepts as the original.」

## 限制同安全邊界
- 只做一般教材無障礙版本，唔做個別學生支援計劃、診斷或治療決定；個別需要交專業人士。
- 唔用真實小朋友資料做範例，學習紀錄唔上傳第三方。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Maintain accessible versions of learning materials and verify learning-goal parity across large-print, read-aloud, low-stimulation and SEN editions.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check whether this simplified worksheet still teaches the same concepts as the original.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
