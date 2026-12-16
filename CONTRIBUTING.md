# 贡献指南

本仓库收录 Minecraft 模组开发、排查与验收的经验。内容分两层：`skills/<name>/SKILL.md` 是流程，`skills/<name>/references/lessons/*.md` 是经验条目。两者用途不同，改法也不同。

先看你要做什么，再读对应小节。

| 你要做的事 | 看哪节 |
| --- | --- |
| 修正或补充一条已有经验 | [改经验](#改经验) |
| 加一条新经验 | [加经验](#加经验) |
| 加一个新技能 | [加技能](#加技能) |

三条都对[内容红线](#内容红线)生效，提交前必须跑一遍扫描。

## 改经验

经验文件按固定五段组织，一段都不能少：

```markdown
## 一句话说清这条经验解决什么问题

- **适用条件** 什么情况下这条经验成立
- **观察到的现象** 会看到什么，包括容易误判的现象
- **判断依据** 靠什么区分原因，查哪里
- **做法** 具体怎么做
- **反例/坑** 什么做法会失败，为什么
```

改的时候：

- 只改受影响的那一段或那一节，不顺手重写同文件的其他条目。
- 「适用条件」写触发前提，不写背景故事。「反例/坑」写会造成错误结论的具体做法，不写「注意谨慎」这类空话。
- 涉及版本差异时，写判断条件而不是版本号。写「当该 setter 委托给全服对象时」，不写「在某版本某构建上」——读者要用自己的版本套。
- 用语按第二人称指导（「你要核对…」「你可以先…」），不写「我在某个项目里发现…」。

## 加经验

**不要新建文件。** 每个技能只有一个 `references/lessons/` 文件（`mc-server-state` 有两个，因为主题分得开：出生与重生、会话与施工），`SKILL.md` 末尾链向它们。加新文件会脱离这条引用链，读的人找不到。

在对应的 lessons 文件末尾追加一节，标题写清这条经验解决什么问题，然后按上面五段填。

选文件看主题而不是看项目：跨分支传播、第三方共存归 `mc-port-and-integration`；服务端权威状态归 `mc-server-state`；证据分层、替代环境归 `mc-verify-change`。不确定就按「这条经验在什么时候必须被想起来」来选，选完在 `SKILL.md` 对应小节补一句指向。

## 加技能

新技能是一个目录 `skills/<name>/`，至少要 `SKILL.md`，需要经验资料时加 `references/lessons/`。

硬性要求：

1. **目录名即技能名**，只用小写字母、数字、连字符（`^[a-z0-9]+(-[a-z0-9]+)*$`）。frontmatter 里的 `name` 必须与目录名完全一致。
2. **frontmatter 两个字段都是必填**：`name` 和 `description`。
3. **`description` 写「什么时候该读它」，一到两句话**。这句话会常驻模型上下文、每个会话都计入，所以要写触发条件，不要写功能清单，也不要写「本技能包含…」。控制在 100 字以内。
4. **正文是流程，不是案例**。判断依据、检查项、取舍原则放正文；具体数值、历史结论、某个项目的具体类名放 `references/lessons/`。
5. **在 `mc-discipline` 的路由表加一行**。`mc-discipline` 是入口技能，其他技能靠它的表被发现。不加这一行，新技能等于不存在。
6. **不要拆得过细**。每个技能对应一个独立的失败域。合并两个不同失败域会让上下文变长、选择变模糊；拆出只服务单一场景的技能则会增加常驻成本。

写完后自查：把这条技能的 `description` 单独拿出来看，能否在不读正文的情况下判断「我该不该用它」。判断不了就重写。

## 内容红线

本仓库是通用经验库，不承载任何具体项目的身份信息。原因很直接：带上项目身份，经验就只在那个项目里成立；剥掉身份，读者才能套到自己的版本上。

**不能出现**：

| 类别 | 例子 | 为什么 |
| --- | --- | --- |
| 具体项目名 | 模组名、内部项目名、组织名 | 经验要跨项目成立 |
| 私有类名与包路径 | 内部实现类、`a.b.c` 形式包路径 | 泄露结构，且无法被读者核对 |
| 仓库与 PR/Issue 链接 | `github.com/...`、`pull/`、`issues/` | 外部读者看不到或无权访问 |
| 第三方模组名 | 特定联动模组、界面框架、模型工具 | 改成能力描述（「某能量 API」「第三方界面框架」）更可迁移 |
| 固定版本与构建号 | 游戏、加载器、工具和 SDK 的版本字符串 | 版本会过期，判断条件不会 |
| 私有环境 | 账户、主机名、内网地址、绝对工作路径 | 只在本机成立，还会暴露环境信息 |

可以保留 Minecraft、加载器、工具链和 SDK 的公开 API 名（如 `ServerLevel.setRespawnData`、`IMixinConfigPlugin`）、协议与文件格式名、通用术语。引用公开接口时写清适用条件。

判断方法：换一家公司、换一个模组，这条经验还成立吗？成立就写，只在原项目成立就不写。

### 提交前跑这个扫描

在仓库根目录用 Bash 和 Python 3 运行下面两段命令。第一段扫描 `skills/` 下所有 Markdown 文件，六组都应为 0。命中时会打印文件、行号与匹配片段，并以非零状态退出。

```bash
python3 -B - <<'PY'
from pathlib import Path
import re

rules = {
    '项目': (r'Avaritia|HarvestFestival|RuneForge|SAOMenu|AIBuilder|Nova[-_ ]?Committee|'
           r'SkyResources|DurabilityViewer|无尽|中子|洞虚|纳须弥|超立方体|终焉|矩阵'),
    '模组': (r'(?<![a-z0-9])(?:AE2|Create|Thermal|Jade)(?![a-z0-9])|Mekanism|Pixelmon|'
           r'LDLib2?|Apricity|GeckoLib|Blockbench|Botania|ProjectE|SlashBlade|Ender[ _-]?IO|'
           r'Industrial[ _-]?Foregoing|Draconic[ _-]?Evolution|PneumaticCraft|Refined[ _-]?Storage|'
           r'Curios|KubeJS|CraftTweaker|Rainbow[ _-]?Compound|Applied[ _-]?Energistics'),
    '链接与工单': r'https?://|github\.com|gitlab\.com|(?:pull|issues?|merge_requests)/|#\d+|(?:PR|Issue)\s*\d+',
    '私有标识': (r'CreatorDraft|CreatorSurface|CreatorWorkspace|FarmHudController|NpcVisitService|'
               r'RtsPlacement|RtsGhostMesh|RtsOverheadCamera|BlueprintGeometry|NpcDialoguePortrait|'
               r'NeutronRing|InfinityRing|LibraryScreen|PersonalLevelData|'
               r'(?:com|org|net|dev|io|cn|committee)[./][a-z_]\w*[./][a-z_]\w*'),
    '版本与构建': r'\d+(?:\.\d+){2,}|(?<![\d.])[1-9]\d*\.\d+|(?:build|构建号?)\s*[-#:]?\s*\d+',
    '私有路径与主机': (r'/(?:srv|home|Users|root|opt|var/lib)/|(?<![a-z])[a-z]:[\\/]|mc-test|win-mini|'
                   r'dsh[-_](?:evidence|home)|(?<!\d)(?:10\.\d+|192\.168|172\.(?:1[6-9]|2\d|3[01])|'
                   r'100\.(?:6[4-9]|[7-9]\d|1[01]\d|12[0-7]))\.'),
}
files = sorted(Path('skills').rglob('*.md'))
if not files:
    raise SystemExit('没有技能文档')
rows = [(p, i, line) for p in files for i, line in enumerate(p.read_text(encoding='utf-8').splitlines(), 1)]
failed = False
for label, pattern in rules.items():
    rule = re.compile(pattern, re.I)
    hits = [(p, i, m[0]) for p, i, line in rows for m in rule.finditer(line)]
    print(label, len(hits))
    for p, i, match in hits:
        print(f'  {p}:{i} {match}')
    failed |= bool(hits)
raise SystemExit(int(failed))
PY
```

扫描只覆盖已知名称和常见写法。你还要通读新增内容，检查未列出的私有标识、账号和路径。数字和包名模式也可能命中普通小数或公开接口，遇到误报先核实含义。新增屏蔽词时保留原来的匹配范围。

### 结构自查

第二段按仓库的一行式 `name`、`description` 检查头部。逐个打印描述字数、经验文件数与条目数，再核对路由表。每条经验按模板顺序写五个非空字段。入口没有经验文件，服务端保留两份，其余技能各一份。技能目录不放 `package.json` 或 `node_modules`。

```bash
python3 -B - <<'PY'
from pathlib import Path
import re

root = Path('skills')
entry = 'mc-discipline'
labels = ['适用条件', '观察到的现象', '判断依据', '做法', '反例/坑']
dirs = sorted(p for p in root.iterdir() if p.is_dir())

def check(ok, where):
    if not ok:
        raise SystemExit(f'检查失败 {where}')

def text(path):
    return path.read_text(encoding='utf-8')

for p in root.rglob('*'):
    check(p.name not in {'package.json', 'node_modules'}, p)
for p in root.rglob('*.md'):
    for link in re.findall(r'\]\(([^)]+)\)', text(p)):
        target = link.split('#')[0].strip('<>')
        if target:
            check((p.parent / target).is_file(), f'{p} -> {link}')

files = entries = 0
for d in dirs:
    name = d.name
    check(re.fullmatch(r'[a-z0-9]+(-[a-z0-9]+)*', name), name)
    doc = text(d / 'SKILL.md')
    fm = re.match(r'\A---\n(.*?)\n---\n', doc, re.S)
    check(fm, f'{name} frontmatter')
    keys = re.findall(r'^(name|description):[ \t]*(.*)$', fm[1], re.M)
    values = dict(keys)
    desc = values.get('description', '').strip()
    check(len(keys) == 2 and values.get('name') == name, f'{name} name')
    check(1 <= len(desc) <= 100, f'{name} description {len(desc)}')
    lessons = sorted(d.glob('references/lessons/**/*.md'))
    expected = {entry: 0, 'mc-server-state': 2}.get(name, 1)
    links = re.findall(r'\]\((references/lessons/[^)]+\.md)\)', doc)
    check(len(lessons) == expected and sorted(d / x for x in links) == lessons, f'{name} lessons')
    count = 0
    for path in lessons:
        sections = re.split(r'^## +', text(path), flags=re.M)[1:]
        check(sections, path)
        for section in sections:
            title, _, body = section.partition('\n')
            fields = re.findall(r'^- \*\*([^*]+)\*\*[ \t]+\S.*$', body, re.M)
            check(title.strip() and fields == labels, f'{path} {title}')
        count += len(sections)
    files += len(lessons)
    entries += count
    print(name, 'description', len(desc), '经验文件', len(lessons), '条目', count)

router = text(root / entry / 'SKILL.md')
routes = re.findall(r'^\|[^|]+\|\s*`([^`]+)`[^|]*\|$', router, re.M)
check(sorted(routes) == [d.name for d in dirs if d.name != entry], '路由缺失、重复或多余')
print('技能', len(dirs), '路由', len(routes), '经验文件', files, '五段条目', entries)
print('文件断链 0，技能内 package.json 和 node_modules 0')
PY
```

还要用实际加载器确认技能能列出、正文能读回、经验文件能从该技能目录打开。文件检查仅核对行内链接的目标文件，改动页内锚点时另查目标标题。

## 提交与审核

- 一个提交做一件事：改一条经验、加一个技能、修一处断链分别提交，不要混在一起。
- 提交说明写清改了什么、为什么改。修正一条错误经验时，说明原来错在哪会造成什么误判。
- 从 fork 开分支提 PR。不接受直接推主干。
- 审核看三件事：经验是否可迁移（无项目身份）、五段结构是否齐、是否已在路由表暴露。内容正确但结构不全的会被要求补齐，不会直接合并。

## 许可

提交即表示同意以本仓库的 [MIT 许可证](LICENSE) 分发你的贡献。