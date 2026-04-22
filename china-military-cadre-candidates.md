# CHI PRC MAN 军政干部候选记录

## 当前适配文件命名

目前三份原版适配文件已经统一为：

- `history/general/add_chi_shared_advisors.txt`
- `history/general/add_prc_shared_advisors.txt`
- `history/general/add_man_shared_advisors.txt`

## 已经自动处理过的角色

这些角色已经按“`retire_character + generate_character` 重建原版同 token 人物”的方式处理：

### CHI

- `CHI_xiao_yisu`
- `CHI_he_yingqin`
- `CHI_hsueh_yueh`
- `CHI_huang_qixiang`
- `CHI_zhang_zhizhong`
- `CHI_yu_hanmou`
- `CHI_jiang_baili`
- `CHI_chen_jitang`
- `CHI_li_zongren`

### PRC

- `PRC_xu_xiangqian`

### MAN

- 当前暂未新增同 token 重建对象，先只做 `MAN_plus` 角色补充。

## 待人工决定的偏军政干部候选

下面这些角色都满足“原版存在内阁/顾问 role，但没有陆军将领 role，且具有一定军人背景或军政双重身份”的条件；是否要重建为将领，需要你按设计取舍。

### CHI

| Token | 原版位置 | 当前 role | 情况 | 建议 |
| --- | --- | --- | --- | --- |
| 当前无 | - | - | `CHI_jiang_baili`、`CHI_chen_jitang`、`CHI_li_zongren` 已经处理 | - |

### PRC

| Token | 原版位置 | 当前 role | 情况 | 建议 |
| --- | --- | --- | --- | --- |
| `PRC_yang_zhicheng` | `common/characters/PRC.txt:2750` | `high_command` | 偏军政干部，具军职背景 | 由你决定 |
| `PRC_he_cheng` | `common/characters/PRC.txt:2775` | `high_command` | 偏军政干部，具军职背景 | 由你决定 |
| `PRC_li_xiannian` | `common/characters/PRC.txt:2800` | `high_command` | 军政双重身份，但更偏党政干部 | 由你决定 |
| `PRC_chu_qing` | `common/characters/PRC.txt:2825` | `high_command` | 偏军政干部 | 由你决定 |
| `PRC_yang_shangkun` | `common/characters/PRC.txt:2851` | `high_command` | 军政双重身份，但更偏干部路线 | 由你决定 |

#### PRC 中暂不建议自动处理

| Token | 原版位置 | 情况 | 原因 |
| --- | --- | --- | --- |
| `PRC_deng_ye_peng` | `common/characters/PRC.txt:2724` | 原版占位/疑似虚构 | 原版注释直接写了 “Cannot confirm the existence of this person” |
| `PRC_ma_jin` | `common/characters/PRC.txt:2007` | 原版异常角色 | 原版注释直接写了异常说明，不适合继续堆适配 |

### MAN

| Token | 原版位置 | 当前 role | 情况 | 建议 |
| --- | --- | --- | --- | --- |
| `MAN_aisin_gioro_xiqia` | `common/characters/MAN.txt:313` | `high_command` | 原版自己注释了 “Not a general at the time” | 强烈建议你亲自决定 |
| `MAN_guan_xingde` | `common/characters/MAN.txt:534` | `army_chief` | 明显带军事背景，但原版只给内阁身份 | 由你决定 |
| `MAN_yonimitsu_kasahara` | `common/characters/MAN.txt:649` | `high_command` | 军事高层背景，但原版在开局历史中未正常招募 | 由你决定 |
| `MAN_kyoiji_tomonaga` | `common/characters/MAN.txt:676` | `high_command` | 同上 | 由你决定 |
| `MAN_hesehn_tiemei` | `common/characters/MAN.txt:702` | `high_command` | 同上 | 由你决定 |
| `MAN_yuan_jinkai` | `common/characters/MAN.txt:914` | `army_chief` | 军事色彩较强 | 由你决定 |
| `MAN_ding_chao` | `common/characters/MAN.txt:967` | `high_command` | 军政双重身份明显 | 由你决定 |
| `MAN_li_zhaolin` | `common/characters/MAN.txt:994` | `high_command` | 更偏抗联军政干部 | 由你决定 |
| `MAN_kanjurjab` | `common/characters/MAN.txt:1064` | `high_command` | 具军事背景，但是否需要做正式将领要看设计 | 由你决定 |

#### MAN 中需要特别注意

- `MAN_yonimitsu_kasahara`
- `MAN_kyoiji_tomonaga`
- `MAN_hesehn_tiemei`
- `MAN_guan_xingde`

这几位虽然在原版 `common/characters/MAN.txt` 里存在军事顾问 role，但在原版 `history/countries/MAN - Manchukou.txt` 中并不是正常开局招募对象，至少有一部分是被注释掉的。因此如果要重建，不只是“补将领身份”，还涉及“是否应该开局登场”的设计问题。

## 当前建议

如果下一步继续自动适配，优先顺序建议如下：

1. `PRC_yang_zhicheng`
2. `PRC_he_cheng`
3. `MAN_guan_xingde`
4. `MAN_yuan_jinkai`
5. `MAN_ding_chao`
6. `MAN_li_zhaolin`

如果要保守处理，则先不要自动动以下角色：

- `PRC_deng_ye_peng`
- `PRC_ma_jin`
- `MAN_aisin_gioro_xiqia`
- `MAN_yonimitsu_kasahara`
- `MAN_kyoiji_tomonaga`
- `MAN_hesehn_tiemei`
