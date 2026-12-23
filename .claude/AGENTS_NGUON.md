# Nhân viên AI chuyên môn (.claude/agents)

Các file trong `.claude/agents/` là "nhân viên AI" có vai trò sẵn, lấy nguyên văn (chỉ đổi `name` sang dạng chữ thường có gạch nối và bỏ trường `color`) từ
[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) tại commit `dca2ec4`, giấy phép MIT
(bản giấy phép: `.claude/agents-LICENSE-agency-agents.txt`).

Claude Code tự dùng đúng vai khi việc khớp mô tả, hoặc gọi thẳng: "dùng agent code-reviewer review thay đổi này".
Chỉ lấy các vai hợp với dự án này, không lấy cả bộ. Đây chỉ là file mô tả, không phải code chạy.

| Tên agent | Vai gốc | File gốc |
|---|---|---|
| `code-reviewer` | Code Reviewer | `engineering/engineering-code-reviewer.md` |
| `reality-checker` | Reality Checker | `testing/testing-reality-checker.md` |
| `application-security-engineer` | Application Security Engineer | `security/security-appsec-engineer.md` |
| `ai-generated-code-security-auditor` | AI-Generated Code Security Auditor | `security/security-ai-generated-code-auditor.md` |
| `frontend-developer` | Frontend Developer | `engineering/engineering-frontend-developer.md` |
| `mobile-release-engineer` | Mobile Release Engineer | `engineering/engineering-mobile-release-engineer.md` |

Cập nhật: tải lại file gốc từ repo trên rồi chạy lại cùng cách chỉnh như trên.
