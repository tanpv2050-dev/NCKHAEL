# Từ điển dữ liệu
Sheet vận hành: Students, Events, Items, AI_Log, Speaking, Bank, Batches, Lessons, Notes, Recs, Writing, WritingScores.
Bảng xuất nghiên cứu (nút "Xuất dữ liệu nghiên cứu", ghi đè mỗi lần xuất):
- AEL_Students(ResearchCode, Class, ResearchGroup, CreatedAt)
- AEL_AssessmentResults(ResultID, ResearchCode, AssessmentType Entry/Post/Delayed, SkillCode L/S/R/W/V/G, NormalizedScore 0–100, RaterID, VerifiedByTeacher, SubmittedAt)
- AEL_AIRecommendations(RecID, ResearchCode, TargetSkill, Level, Score, AlgorithmVersion, Explanation_VI, Source, CreatedAt)
- AEL_AIInteractions(InteractionID, ResearchCode, PromptCategory, SanitizedPrompt≤300, AIResponseSummary≤200, FlaggedByTeacher, Timestamp)
- AEL_LearningProgress(ResearchCode, Sessions, Level, TalkMinutes)
Nhóm: TN1→EXP-ADAPTIVE, TN2→CTRL-FIXED, DC→CTRL-NORMAL. Không có họ tên; dữ liệu mã DEMO bị loại.
Lưu ý: kỹ năng V/G là tiểu kỹ năng từ bài kiểm tra từ vựng–ngữ pháp, không phải L/S/R/W.

## Bảng mới ở 2.4
- Events: thêm loại `guard` (item = nơi xảy ra; value = số lần; extra = paste/drop/copy/burst/blur), `aiflag` (ask_answer), `wtime` (value = giây gõ, extra = số từ).
- AITeacher(ts, id, days, risk, level, stats, summary, src): bản ghi mỗi lần giáo viên mở nhận xét.
- Diary(ts, no, kind, date, phase, author, role, content, method, result, evidence, ref, prev, hash): kind = entry | correction | confirm; hash = SHA-256(prev | các trường | ts).

## Cập nhật 2.4.1 – Diary (15 cột)
Thêm cột thứ 15 `place` (Địa điểm thực hiện, theo Phụ lục V). Cột này chỉ đưa vào chuỗi băm khi không rỗng nên các dòng cũ vẫn xác minh được.
