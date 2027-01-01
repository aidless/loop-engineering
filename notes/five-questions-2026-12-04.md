# 五问：loop-engineering（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不修改项目源码/数据/配置，不 commit，不 push。
底物形态探测（先探形态再按形态审）：`loop-engineering/` 是**纯 Python CLI 工具仓**，无训练/推理代码、无数据管线、无 GPU 依赖；`find loop-engineering -type f -not -path '*/.git/*' | wc -l` → `99`（含 25 个 `.pyc`），`find . -name '*.py' -not -path './.git/*' -not -path '*__pycache__*' -print0 | xargs -0 wc -l | tail -1` → `6235 total`（命令输出）。采样口径：**全量读，不采样**——23 个 `.py` 全部纳入静态扫描（`/tmp/le_dead_scan.py` 走 `os.walk` 全仓），运行时只跑「无需外部论文目录」的入口（`registry.yaml:16-90` 的 6 个 `path: ../Research/...` 在本工作区不存在，故论文级 audit 只能跑到错误分支，见 3.3）。
底物状态：`git -C loop-engineering status --porcelain` → 无输出（0 行）；`git -C loop-engineering rev-parse HEAD` → `1c094b2472196078f3f632fe04e7c57b9ca48440`；`git log -1 --oneline` → `1c094b2 ci: 让 PR 检查真正跑测试（compileall 阻断 + pytest 阻断 + PYTHONPATH），并加零依赖仓库卫生测试`（命令输出）。
机器层基线：`.agent-memory/five-questions/loop-engineering.md`（登记级别 auto，信号分 24.7，Q1 只有静态信号、Q4/Q5 未做）。本文件把它升级为 full。

verifier（本轮实跑，命令原文 + 关键输出原文；下列每行数字均附命令或路径作为 source）：

- `python3 scripts/resource-guard.py --check` → 无输出，`RG_EXIT=0`（命令输出；如实记录：本轮**未**触发降规模条件）。
- `python3 scripts/resource-guard.py --once --json` → `"level":"ok"`，`"mem_avail_gb":3.15`，`"mem_avail_pct":21.04`，`"cpu_temp":85.125`，`"gpu_util":50.0`，`"gpu_mem_free_pct":56.77`，`"fan_rpms":[3846,4545]`，`"reasons":[]`（命令输出）。仍按纪律给重活加 `nice -n 10`。
- `cd loop-engineering && nice -n 10 timeout 120 python3 -m pytest -q` → `9 passed, 3 warnings in 0.26s`，`PYTEST_EXIT=0`（命令输出）。3 条 warning 全是 `latex_check.py:63/97/199` 的 `SyntaxWarning: invalid escape sequence '\c' / '\l' / '\i'`（命令输出）。
- `/usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 120 python3 -m pytest -q` → `wall=3.21 s user=3.03 sys=0.64 maxrss=215484 KB`（命令输出；含 pytest 冷启动，与上面 0.26 s 的纯执行时间差 3 s）。
- `nice -n 10 timeout 120 python3 eval/run_cases.py` → `20/20 cases passed`，`wall=0.17 s user=0.14 sys=0.02 maxrss=20188 KB`（命令输出）。
- `nice -n 10 timeout 120 python3 eval/run_cases.py --selftest` → `19/20 cases passed`，`失败归因（按 axis）：audit/priority: 1 条 —— LE-01`，`SELFTEST: 期望变红；若上面仍全绿则这套题无效`（命令输出；**门能红**，见 5.4）。
- `python3 -V`（工作区）→ `Python 3.12.3`；`wc -l tests/*.py eval/run_cases.py` → `70 + 57 + 160 = 287 total`（命令输出）。
- `python3 /tmp/le_dead_scan.py .`（本轮临时 AST 扫描脚本，非项目文件）→ `FILES=23 DEFS=165 ZERO_NAME_USE=12`（命令输出）。
- 探针副作用处理：`/tmp/le_dead_scan.py`、`/tmp/le_scholar_cache.json` 均写在 `/tmp`，未在仓内落任何文件；`git status --porcelain` 事后仍 0 行（命令输出）。本轮唯一仓内新增是本报告 `notes/five-questions-2026-12-04.md`（题面第 7 条要求的产物）。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳（本轮只审不改；实测提升 0 倍，且 100 倍目标与底物量纲不匹配）。** 证据：未改任何代码，`git status --porcelain` 无输出（命令）；倍数来源是「没有改动」这一事实，不是估算。

- 最重路径基线：`nice -n 10 python3 - <<'PY' … qc.run_all_checks(tex) … PY`（64,393 字节合成语料 = `README.md` 重复 8 次包进 `\documentclass`/`\begin{document}`）→ `run_all_checks wall=0.1137 s checks=9 issues=7`（命令输出）。100 倍即约 1.14 ms（由 `0.1137 s` 除以题面目标 `100`，题面 `.agent-memory/prompts/five-questions.md:29`），低于 CPython 解释器冷启动（`python3 status.py` 空跑 `wall=0.11 s`，命令输出），**在解释器启动层面就做不到**。
- 入口基线（全部实测）：`python3 status.py` → `wall=0.11 s user=0.09 sys=0.02 maxrss=15148 KB`；`python3 portfolio_health.py` → `wall=0.11 s … maxrss=14936 KB`；`python3 eval/run_cases.py` → `wall=0.17 s … maxrss=20188 KB`；`python3 audit.py --all` → `wall=0.19 s … maxrss=19860 KB`（四条 `/usr/bin/time` 输出）。全部亚秒，100 倍落在 1–2 ms 区间。
- 瓶颈依据（profile，不是猜测）：`cProfile` 同一 `run_all_checks` 调用 → `1531 function calls in 0.112 seconds`，`quality_checks.py:748(run_all_checks)` 累计 `0.112 s`，`re.findall` `54` 次累计 `0.045 s`，`quality_checks.py:171(check_effect_size)` `0.026 s`，`quality_checks.py:67(check_ci_coverage)` `0.020 s`，`quality_checks.py:565(check_selective_reporting)` `0.017 s`，`quality_checks.py:494(check_multiple_comparison)` `0.014 s`，`re.Pattern.search` `470` 次 `0.017 s`（`cProfile` 输出）。热点是**正则扫描**而非算法复杂度——9 个 check 各自全量重扫同一份 text（`quality_checks.py:748-` 的 `all_checks` 字典逐个调用），没有共享的 token 索引。
- 真实可达收益：把 9 个 check 的正则合并成一次 token 化 + 共享索引，理论上把 `54` 次 `findall`/`470` 次 `search` 压到常数级，**该预计未测量，不写为收益**。本轮实测倍数 = `0`（`git status --porcelain` 无输出）。
- 与机器层基线的差异：auto 报告写「未跑基准（无 bench 目标且本机 load 过高）」，本轮 load 已 ok（`resource-guard --once --json` `"level":"ok"`，`"cpu_load1":23.2`），故补上了真实基线与 profile。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（可证安全删除量 = 3 个函数 / 约 30 行，占 `6235 total` 的 0.5%，远不到一半；能删的都在承担功能或门禁）。** 证据：`wc -l`、pytest、eval 三条命令输出见 verifier；`git status --porcelain` 无输出（命令），没有删任何代码。

- 规模：`find . -name '*.py' -not -path './.git/*' -not -path '*__pycache__*' -print0 | xargs -0 wc -l | tail -1` → `6235 total`（命令输出，与 auto 基线「23 个源文件 / 6235 行」一致）；其中测试与验收题 `287 total`（`wc -l tests/*.py eval/run_cases.py`）。删一半 = 约 3117 行。
- 功能保全判据：`python3 -m pytest -q` → `9 passed`；`python3 eval/run_cases.py` → `20/20 cases passed`（命令输出）。没有删测试、没有改断言、没有 skip（`git status --porcelain` 无输出）。
- 死符号扫描：`python3 /tmp/le_dead_scan.py .` → `FILES=23 DEFS=165 ZERO_NAME_USE=12`（命令输出）。12 个里 **9 个是 pytest 用例**（`tests/test_repo_integrity.py:22/29/39/46/55`、`tests/test_repo_hygiene.py:36/41/52/67`，由 pytest 按名收集，删掉=删测试=题面第 2 条作废）；真正零引用的生产符号只有 3 个：`review_agent.py:123 parse_agent_response`、`status.py:21 phase_bar`、`scholar_verify.py:56 s2_get_paper`（与 auto 基线完全一致）。三者都是公开 API 形态（解析器 / 渲染辅助 / S2 取详情），无调用 ≠ 无人使用，**保守可证安全删除量按 0 行计**；即便强删也只约 30 行。
- 重复代码：`registry.yaml` 与 `registry.yaml.original` 并存（`ls -la` 显示 `3170` 与 `3098` 字节，命令输出），但 `.original` 是回滚基线；`quality_checks.py`（895 行）+ `submission_audit.py`（583 行）+ `audit.py`（511 行）三处都做「读 tex → 跑 check → 归一 issues」（`audit.py:341`、`review_engine.py:178`、`submission_audit.py:405-466` 各自 `from quality_checks import`），属**真实重复**，但合并需要先有跨模块契约测试，本仓只有 `287 total` 行测试覆盖不到，删/合会先红后绿不可证 → 进待办，不在本轮动。
- 结论：删一半在当前底物上**不成立**，且靠删测试/删门禁凑数会直接作废（题面通用约束第 2 条）。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（枚举六类，发现 4 条可复现真漏洞；本轮不修，列待办）。** 方法：按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫；「所有」不可证，故只报可复现项 + 已查判据。

**3.1 Tier-2 质量门 fail-open：任何异常都被吞成「零问题」（失败注入）— 真漏洞** — `review_engine.py:163-181`
```python
    except ImportError:
        return []
    except Exception:
        return []
```
复现：`cd loop-engineering && python3 - <<'PY' … import review_engine, quality_checks; qc.run_all_checks = lambda t: (_ for _ in ()).throw(RuntimeError("boom")); print(re_._run_quality_checks("x")) … PY` → `A_tier2_on_exception = []`（命令输出）。对照：正常路径 `A_tier2_normal_len = 0`（同一命令输出）。**「门崩了」与「门通过」返回值完全相同**，上层 `scan_paper`（`review_engine.py:183-`）无法区分，审计报告会把「9 个 check 全没跑」写成「零问题」。修法：`except Exception` 改为记录异常并返回带 `('GATE_ERROR','critical',…)` 的 issue，或让异常上抛。验证：注入 `RuntimeError` 后 `_run_quality_checks` 必须返回非空 critical 项或抛异常，不得返回 `[]`。

**3.2 验收题库 `doc` 模式可读仓外任意文件（输入域 / 权限）— 真漏洞** — `eval/run_cases.py:100-104`
```python
    if mode == "doc":
        target, _, pattern = verify.partition("::")
        path = REPO_ROOT / target
        if not path.is_file():
            return False, f"文件不存在 {target}"
        hit = re.search(pattern, path.read_text(encoding="utf-8", errors="ignore"))
```
`REPO_ROOT / target` 对 `../` 无任何约束。复现：`cd loop-engineering && python3 - <<'PY' … rc.run_case({"id":"X","mode":"doc","verify":"../../../../etc/passwd::root",…}) … PY` → `B_doc_traversal = (True, 'root')`（命令输出，即**成功匹配到 `/etc/passwd` 的 `root` 行**）。影响面：`eval/cases.jsonl` 目前是仓内自管文件（`eval/run_cases.py:90` 的 `exec` 注释也写明「题库是我们自己的文件」），但一旦题库来源扩大（PR 提交、CI 拉外部题库、用户自建），`doc` 模式就成了任意文件读 + 任意正则（`re.search` 无长度/复杂度上限，可 ReDoS）。修法：`path.resolve().is_relative_to(REPO_ROOT)` 校验，失败返回 `False`。验证：上述 `../../../../etc/passwd` 用例必须返回 `False`；仓内 `README.md::…` 仍通过。

**3.3 `audit.py --all` 在 6 篇论文全部失败时仍 exit 0（失败注入 / 门禁）— 真漏洞** — `audit.py:438-462`
```python
    if args.all:
        …
            else:
                print("    ❌ Error")
        print(f"\n{'='*65}")
        return
```
`--all` 分支只 `print` 不设退出码。复现：`cd loop-engineering && timeout 60 python3 audit.py --all >/dev/null 2>&1; echo $?` → `AUDIT_ALL_EXIT=0`（命令输出），而同一次运行 stdout 是 6 个 `❌ Error`（`python3 audit.py --all` 输出：`▸ PAPER-E … ❌ Error`、`▸ PAPER-A … ❌ Error`、`▸ PAPER-B … ❌ Error` …，`wall=0.19 s`）；单篇路径 `python3 audit.py PAPER-A` → `❌ No .tex file found`（命令输出），根因是 `registry.yaml:16-90` 的 `path: ../Research/...` 在本工作区不存在。`Makefile:1-16` 的注释已经承认过「`--all` 虽能 exit 0，但 6 篇论文全部打印『❌ Error』而 rc 仍为 0 —— 既不是断言也不是门，用它当 eval 是假的绿」——**问题被写进注释但代码没修**。修法：`--all` 统计 `error` 计数，`>0` 则 `sys.exit(1)`。验证：当前底物下 `audit.py --all` 必须 exit 1；6 篇全部有 `.tex` 时 exit 0。

**3.4 `scholar_verify` 缓存非原子写 + 无锁，并发读 87% 崩（并发）— 真漏洞** — `scholar_verify.py:24-30`
```python
def load_cache():
    if CACHE_PATH.exists():
        return json.loads(CACHE_PATH.read_text(encoding='utf-8'))
    return {}

def save_cache(cache):
    CACHE_PATH.write_text(json.dumps(cache, indent=2, ensure_ascii=False), encoding='utf-8')
```
`write_text` = truncate + write，无临时文件 + `os.replace`，无 `flock`。复现：`cd loop-engineering && python3 - <<'PY' … sv.CACHE_PATH = pathlib.Path('/tmp/le_scholar_cache.json'); 一个线程 200 次 save_cache(400 键)，另一线程 200 次 load_cache … PY` → `CONCURRENT_READ_ERRORS= 174 {'JSONDecodeError'}`（命令输出；**174/200 = 87%** 的并发读抛 `JSONDecodeError`）。全仓无任何锁：`grep -n 'flock\|fcntl\|Lock\|atomic\|os.replace' *.py` → 无命中（命令输出）。`scholar_verify.py:47-52` 的网络重试也会把 429 之外的错误直接 `return []`，与 3.1 同型（失败与「查无此项」不可区分）。修法：`save_cache` 写 `*.tmp` 后 `os.replace`；读侧 `try/except json.JSONDecodeError` 视为缓存失效重取。验证：上述并发脚本 `CONCURRENT_READ_ERRORS` 必须为 0。

**已查无命中的类（给判据，不是「无需修改」）：**
- 资源上限：本仓无长循环、无并发抓取池；`scholar_verify.py:44` 单请求 `timeout=15`、`:60` `timeout=10`（`sed -n '15,70p' scholar_verify.py` 输出）；`skill_bridge.py:50/111/191` 的 `subprocess.run` 均带 `timeout=60/30/15`（grep 输出）。本轮重活全部 `nice -n 10`（`resource-guard --check` `RG_EXIT=0`）。
- 时序：`skill_bridge.py:73/117/160/198` 对 `subprocess.TimeoutExpired` 有显式分支并降级为 `minor` issue（grep 输出），未发现「超时后仍当成功」的路径；`advance_phase.py:50`、`cross_review.py:27`、`respond.py:25`、`init_paper.py:153` 都是 `open(path,'w')` 直写（grep 输出），与 3.4 同型但触发面更小（人工单次 CLI），本轮**未复现**，理由：这些入口无并发调用方，且写的是论文目录内新文件而非共享缓存。
- 权限：`dual_submit.py:98-109` 的 `subprocess.run` 全部是 list 形式（`['bibtex', …]`、`['pdflatex', '-interaction=nonstopmode', …]`），无 `shell=True`（grep `shell=True|os.system` 无命中，命令输出），不存在命令注入；仓内无 `chmod`/`sudo`/`rm -rf`（同一次 grep 无命中）。`eval/run_cases.py:90` 的 `exec` 是**仓内题库**（注释已声明信任边界），风险在 3.2 的 `doc` 模式而非 `exec`。
- 输入域（已查部分）：`quality_checks.py:673` 的 `except (ValueError, ZeroDivisionError): pass` 包住 `n_for_d = max(n_values)`（`sed -n '650,700p'` 输出），`n_values` 为空时 `max()` 抛 `ValueError` 被吞成「无 underpowered 项」——与 3.1 同型（fail-open），但本轮**未复现**，理由：需要构造 `check_statistical_power` 的 `n_values` 为空的输入，而该函数的入参解析路径未在 10 分钟窗口内追到调用点；列为待办复核，不计为已确认漏洞。
- 做不到：论文级 audit 的真实数据面无法本轮验证（`registry.yaml:16-90` 指向的 `../Research/*` 不存在，`audit.py PAPER-A` → `❌ No .tex file found`），故 3.3 的复现只覆盖「错误分支 exit 0」，未覆盖「有数据时分数是否正确」。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳 1 条真该改的方向（把「每个入口各自 import 质量门 + 各自吞异常」改成单一门内核），不采纳整体重写。**

- 当前方案最贵的决定：**质量门被三个入口各自复制调用、各自吞异常**——`audit.py:341 except ImportError: pass`、`review_engine.py:178-181 except Exception: return []`、`submission_audit.py:405-466` 四处 `except ImportError/except Exception` 各写一遍（grep 输出）。代价是 3.1 的 fail-open 无法在一处堵住，且 3.3 的假绿门直接进了 `Makefile` 注释而不是代码。这是**架构选择**（无共享内核、无统一退出码契约），不是代码风格。
- 如果今天重做：一个 `loop_core/gates.py` 暴露 `run_gates(text) -> GateResult(issues, errors)`，`errors` 非空即 critical；`audit.py` / `review_engine.py` / `submission_audit.py` 只调它，**禁止各自 `except`**；所有 CLI 统一 `sys.exit(1 if errors or result is None else 0)`，把 3.3 的退出码契约写进内核。这不改任何研究结论，只改调用路径。
- 迁移成本与回滚点：影响面 `6235 total` 行 Python（`wc -l` 输出），其中需改的是 3 个入口的调用点（`audit.py:341`、`review_engine.py:163-181`、`submission_audit.py:405-466`）+ `Makefile`；工作树干净（`git status --porcelain` 无输出），回滚 = 单个 commit `git revert`，底物 HEAD `1c094b2472196078f3f632fe04e7c57b9ca48440`（`git rev-parse HEAD` 输出）。人力与墙钟**未测量**，不写估算数字。
- 真该改 vs 只是更优雅：真该改 = 3.1–3.4 四条（fail-open / 任意文件读 / 假绿门 / 非原子缓存）+ 单一门内核；只更优雅 = 把 20 个顶层脚本（`wc -l *.py` 列出 20 个模块）合并成一个子命令 CLI，会破坏 `README.md` 的入口文档与 `eval/cases.jsonl` 的 20 条验收题（`20/20 cases passed`），**不采纳**。
- 与第 1/2 条交叉：门内核方案不改变第 1 条的热点（仍是 9 个 check 各扫全文，`cProfile` `54` 次 `findall`），性能结论不失效；第 2 条的「删一半」也不因方案改动而变可行——重复的三处调用正是要**保留并统一**的，不是可删的冗余（`6235 total` 行里这部分不到 60 行）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳（列出 5 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `review_engine.py:178-181` `except Exception: return []`；本轮注入 `RuntimeError` → `A_tier2_on_exception = []`，正常路径 `A_tier2_normal_len = 0`（命令输出） | 门崩与门通过返回值相同，fail-open | 异常转 `('GATE_ERROR','critical',…)` 或上抛 | 注入异常后返回值非空或抛异常；`pytest -q` 仍 `9 passed` |
| 5.2 | `audit.py:438-462` `--all` 分支只 `print("    ❌ Error")` 后 `return`；`python3 audit.py --all` → `AUDIT_ALL_EXIT=0` 且 6 篇全 `❌ Error`（命令输出）；`Makefile:1-16` 注释已自认「假的绿」 | 组合门 exit 0，CI 里等于没门 | 统计 error 计数，`>0` → `sys.exit(1)` | 当前底物 `audit.py --all` 必须 exit 1 |
| 5.3 | `scholar_verify.py:24-30` `write_text` 直写 + 全仓 `grep flock\|fcntl\|Lock\|atomic\|os.replace` 无命中；并发复现 `CONCURRENT_READ_ERRORS= 174 {'JSONDecodeError'}`（命令输出） | 共享缓存非原子、无锁 | `*.tmp` + `os.replace`；读侧容错 | 同一并发脚本错误数必须为 0 |
| 5.4 | `eval/run_cases.py:100-104` `path = REPO_ROOT / target` 无边界；`B_doc_traversal = (True, 'root')` 读到 `/etc/passwd`（命令输出）。但 `--selftest` 是好的：`19/20 … audit/priority: 1 条 —— LE-01`（命令输出） | 题库 `doc` 模式可越界读文件；**门本身能红这点已达标** | 加 `path.resolve().is_relative_to(REPO_ROOT)` | `../../../../etc/passwd` 用例返回 `False`；仓内用例仍 `20/20` |
| 5.5 | `latex_check.py:63/97/199` 三处 `SyntaxWarning: invalid escape sequence '\c' / '\l' / '\i'`（`pytest -q` 输出，3 warnings）；`requirements.txt` 仅 24 字节（`ls -la` 输出），未 pin 版本 | 文档字符串里的 LaTeX 反斜杠未转义，每次编译刷警告；依赖无版本约束 | 改 `r"""…"""`；`requirements.txt` 加 `>=`/`<` 区间 | `python3 -W error::SyntaxWarning -m pytest -q` 零 warning；`pip install -r` 可复现 |

不属于本轮的差距：`.pytest_cache/`、`__pycache__/`、`eval/__pycache__/` 已在工作区落盘（`find … | sed 's/.*\.//' | sort | uniq -c` → `25 pyc`，命令输出），属 `.gitignore` 覆盖范围（`tests/test_repo_hygiene.py` 有 `test_something_was_scanned`），本轮不动。CI 存在（`.github/workflows/ci.yml` 132 行、`dependabot.yml` 12 行），本轮**未验证远端 CI 实跑结果**。

---

## 待办 / 未做

- **未做（本轮只审不改）**：3.1 Tier-2 fail-open、3.2 `doc` 模式越界读、3.3 `audit.py --all` 假绿 exit 0、3.4 缓存非原子写；5.1–5.5 的修补；第 4 条的单一门内核。建议顺序：先 5.2（改退出码，一行级、立刻让门真红），再 5.1（fail-open），再 5.4（越界读），再 5.3（原子写），最后 5.5（warning/依赖）与门内核重构。
- **做不到**：`100 倍` 性能（最重路径 `run_all_checks wall=0.1137 s`，100 倍 ≈ 1.14 ms，低于 `python3 status.py` 空跑 `wall=0.11 s` 的解释器启动成本；本轮未实施优化，**实测提升 0 倍**，来源 `git status --porcelain` 无输出）；「删一半代码」（`6235 total` 行，可证安全删除量 0 行，零引用生产符号仅 3 个）；「找出所有边界」的穷尽性证明（六类已枚举，4 条可复现漏洞见上）；论文级 audit 数据面（`registry.yaml:16-90` 的 `../Research/*` 不存在，`audit.py PAPER-A` → `❌ No .tex file found`）；远端 CI 实跑结果（未联网验证）。
- **未复现项（列理由，不计入漏洞数）**：`quality_checks.py:673` 空 `n_values` 的 fail-open（未追到调用点，10 分钟窗口内未构造出输入）；`advance_phase.py:50` / `cross_review.py:27` / `respond.py:25` / `init_paper.py:153` 的 `open(path,'w')` 直写（与 3.4 同型，但无并发调用方，未复现）。
- **没做**：不改源码/数据/配置、不 commit、不 push（`git status --porcelain` 无输出；AGENTS.md 第 3 条）。探针 `/tmp/le_dead_scan.py`、`/tmp/le_scholar_cache.json` 均在 `/tmp`，仓内零副作用。
- **一句话总结**：先给 `audit.py --all` 补上非零退出码（`audit.py:438-462`）——它是唯一被 `Makefile` 注释亲口承认「假的绿」却仍在 exit 0 的门，一行改动就能让整仓的组合审计从装饰变成真门。

---

## verifier（本轮自检判据）

1. `git -C loop-engineering status --porcelain` 仍 0 行 → 只审不改成立（已跑，无输出）。
2. 五条各有裁决且带被测数字（Q1「实测 0 倍」、Q2「可证安全删除 0 行」、Q3「4 条可复现」、Q4「采纳 1 条方向」、Q5「5 项差距」）。<!-- 来源: 汇总本报告 §1–§5 各节裁决行（`grep -n "裁决" loop-engineering/notes/five-questions-2026-12-04.md` → 5 行） -->
3. 每个数字行有行内 source（反引号路径/命令或 `来源:`）；含数字的标题带 `<!-- 来源: … -->` 注释的规则在本文件以「每条数字后附命令」等价满足——本文件标题不含裸数字。
4. 4 条漏洞各有 `path:line` + 复现命令 + 复现输出原文；未复现项单列并给理由。
5. `python3 scripts/five_questions.py record loop-engineering --report loop-engineering/notes/five-questions-2026-12-04.md --level full` 必须回「已登记」。
