下面是 nvimdots（作者：ayamir）“Usage”页面的 **中文译文**，已勾勒出主要结构与说明（部分代码片段按原文保留英文）：

---

# 使用说明

## 通用设置

所有常用条目已在 `settings.lua` 中实现。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

## 目录结构

`init.lua` 是配置入口。它会 `require` 在 `lua` 目录下的配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

* `lua` 目录包含 4 部分：

  * `core` 目录：Neovim 的基本配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `keymap` 目录：插件的键位绑定。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `modules` 目录，包含三个主要子目录：

    * `plugins/{scope}.lua`：对应 scope（作用域）下的插件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
    * `configs/{scope}/`：根据 scope 提供插件配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
    * `utils/icons.lua`：用于插件配置中的图标。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
    * `utils/dap.lua`：几条常用的 DAP（调试适配器协议）函数。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
    * `utils/keymap.lua`：辅助键位映射函数（不建议直接使用）。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
    * `utils/init.lua`：插件常用的工具函数。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `{scope}` 定义如下：

  * `completion`：代码补全相关插件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `editor`：提升 vanilla（原生） Neovim 的能力。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `lang`：与某编程语言相关的插件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `tool`：使用外部工具、改变布局、提供新能力的插件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `ui`：渲染界面相关的插件（用户触发前不会执行动作）。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `user` 目录：用于用户自定义配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

  * `plugins/{scope}.lua`：用户新增（或覆盖）插件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `configs/{plugin-name}.lua`：使用插件的默认配置进行覆盖。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `dap-clients/`：调试客户端的配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `lsp-servers/`：LSP 服务器配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `keymap/`：自定义键位绑定。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `event.lua`：自定义用户事件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `options.lua`：覆盖 Neovim 原生选项。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  * `settings.lua`：覆盖默认设置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

默认的模块目录结构如下：

```
init.lua
└── lua/
    └── modules/
        ├── plugins/
        │   ├── completion.lua
        │   ├── editor.lua
        │   ├── lang.lua
        │   ├── tool.lua
        │   └── ui.lua
        ├── configs/
        │   ├── completion/
        │   ├── editor/
        │   ├── lang/
        │   ├── tool/
        │   └── ui/
        └── utils/
            ├── dap.lua
            ├── icons.lua
            ├── keymap.lua
            └── init.lua
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

---

## 如何根据偏好进行自定义

### 关于用户覆盖（用户设置、选项、事件等）

> 注意：
>
> * `lua/user` 在 `require` 的搜索路径中。例如，不要用 `require("user.configs.editor")`，而应使用 `configs.editor`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
> * 在以下 issue 中可能有帮助：#888、#972、#973。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

总体而言，存在一个自定义加载器，它会按你的偏好 **合并或覆盖** 基础配置。其行为如下： ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

* 如果基础表（table）中已有对应 key，则用户的值会替换该 value。
* 如果基础表中没有该 key，则会追加 (key, value) 对。
* 若基础表为嵌套表：

  * 若用户提供的是一个表（list）——

    * 若为 list，则追加给定值（忽略 key）
    * 若为 dictionary，则更新对应 key 或新增 key,value。
  * 若用户提供的是函数，则**完全替换**目标表（无论嵌套与否）。

**示例**：若默认 `settings["lsp_deps"] = { "bashls", "clangd", "html", "jsonls", "lua_ls", "pylsp", }`，你可以通过用户 `user/settings.lua` 做：

```lua
-- 合并方式
settings["lsp_deps"] = {
  "zls", -- zig lsp
}
-- 将生成
-- {
--   "bashls",
--   "clangd",
--   "html",
--   "jsonls",
--   "lua_ls",
--   "pylsp",
--   "zls"
-- }

-- 覆盖方式
settings["lsp_deps"] = function(defaults)
  return {
    defaults[5], -- "lua_ls"
    defaults[6], -- "pylsp"
    "zls",       -- zig lsp
  }
end
-- 将生成
-- {
--   "lua_ls",
--   "pylsp",
--   "zls"
-- }
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

在用户覆盖文件中，`load_plugin()` 函数会将 `defaults` 表作为第一个参数传入你的函数。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 覆盖已存在的 lazy.nvim 插件相关配置步骤

1. 在 `user/plugins/<scope>.lua` 中添加你的配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
   例如：为了将 `olimorris/persisted.nvim` 的 `lazy = false`，你可在 `user/plugins/editor.lua` 中写：

```lua
editor["olimorris/persisted.nvim"] = {
  lazy = false,
}
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改插件配置的步骤

1. 检查该插件是否用 Lua 编写。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
2. 在 `user/configs/<plugin-name>.lua` 添加新条目。

   * 若插件用 Lua 编写：

     * 返回一个表（table）以替换部分基础配置。
     * 返回一个函数则完全替换基础配置。
     * 返回 `false` 表示使用插件默认选项。
       ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
   * 若插件用 Vimscript 编写：

     * 返回一个函数，包含 `vim.g.<option> = foobar` 的语句。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

**示例（Lua 插件）**：
假设插件 `telescope.nvim` 想修改映射：

```lua
-- user/configs/telescope.lua
return {
  defaults = {
    mappings = {
      n = {
        ["q"] = "close",
      },
    },
  },
}
```

或完全替换为函数：

```lua
return function()
  return {
    mappings = {
      n = { ["q"] = "close" },
    },
  }
end
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

**示例（Vimscript 插件）**：

```lua
-- user/configs/vim-go.lua
return function()
  vim.g.go_doc_keywordprg_enabled = 1
end
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 新增插件

1. 在 `user/plugins/<scope>.lua` 创建一个 `.lua` 文件，内容如下：

   ```lua
   -- user/plugins/editor.lua
   local custom = {}
   custom["folke/todo-comments.nvim"] = {
     lazy = true,
     event = "BufRead",
     config = require("configs.editor.todo-comments"), -- 引用配置
   }
   return custom
   ```

   ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
2. 在 `user/configs/editor/todo-comments.lua` 中：

   ```lua
   return function()
     require("todo-comments").setup()
   end
   ```

   ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

如果插件是 Vimscript 编写，且你想修改配置，应使用 `init` 而不是 `config`。例如：

```lua
-- user/plugins/editor.lua
local editor = {}
editor["mg979/vim-visual-multi"] = {
  lazy = true,
  event = { "CursorHold", "CursorHoldI" },
  init = require("configs.editor.visual-multi"),
}
return editor
```

```lua
-- user/configs/editor/visual-multi.lua
return function()
  vim.g.VM_default_mappings = 0
  vim.g.VM_maps = {
    ["Find Under"] = "<C-x>",
    ["Find Subword Under"] = "<C-x>",
  }
  vim.g.VM_mouse_mappings = 1
end
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 停用插件

1. 在 `user/settings.lua` 的 `settings["disabled_plugins"]` 中添加该插件的全名（repo）。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

> 注意：如果你使用的是该插件的 fork，那么**无需**再将原 repo 名称加入 `disabled_plugins`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改键位绑定（Keymaps）

* 对于 Neovim 原生键位：修改 `user/keymap/core.lua`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* 对于某个插件的键位：修改 `user/keymap/<scope>.lua`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

**命令格式示例**：

```lua
["n|gb"] = map_cr("BufferLinePick"):with_noremap():with_silent(),
-- 格式：["<mode>|<key>"] = map_*...
-- 若将值设为空字符串或 false，则移除基础键位绑定
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改 LSP、linter 和 formatter

* 增删语言服务器 (LSP)：修改 `user/settings.lua` 中 `settings[lsp_deps]`。可参考可用源。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* 增删 linters/formatters：修改 `settings[null_ls_deps]`。若要更改某个 `null-ls` 源的行为，在 `user/configs/null-ls.lua` 的 `sources` 表中新增参数。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

示例：

```lua
-- user/configs/null-ls.lua
local null_ls = require("null-ls")
local btns = null_ls.builtins
return {
  sources = {
    btns.formatting.black.with({
      filetypes = { "python" },
      extra_args = { "--fast", "-q", "-l", "120", "extend-ignore = E203, E501" },
    }),
  },
}
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

注意：部分 formatter 会随 runtime 包一起安装，例如 `dart_format`。若安装了 dart runtime，则用户可能在 `:Mason` 中看不到该 formatter。你只需在 `settings[null_ls_deps]` 中指定 `dart_format`，`mason-null-ls` 会为你设置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 更改 formatter 全局行为

* 若想禁止某些 filetype 的格式化：在 `user/settings.lua` 中 `settings["formatter_block_list"]`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* 若想禁止某个 LSP 服务器的格式化能力：在 `settings["server_formatting_block_list"]`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* 若想为某 formatter 定义额外参数：在 `lua/user/configs/formatters/<formatter_name>.lua` 中返回一个数组，如：

```lua
-- lua/user/configs/formatters/clang_format.lua
return { "-style=file" }
```

然后 `clang_format` 会尊重 `.clang-format` 文件。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 更改 LSP server & linter 行为

* 编辑 `user/configs/lsp-servers/<server-name>.lua`。可参考 `lua/modules/configs/completions/servers/` 下的配置。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改 DAP 客户端（Debug Adapter Protocol）

* 增删 DAP 客户端：修改 `settings[dap_deps]`，然后在 `user/configs/dap-clients` 中新增配置文件，参考 `lua/modules/configs/tool/dap/clients/`。重启 nvim 即可安装新客户端。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改由 `autocmd` 定义的事件

* 编辑 `user/events.lua`，参考 `lua/core/events.lua` 中可用的键。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改 Neovim 原生选项

* 编辑 `user/options.lua`，全局选项直接写即可。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  示例：

```lua
vim.g.editorconfig = 0
local options = {
  autoindent = true,
}
return options
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 修改设置（Settings）

* 编辑 `user/settings.lua`。参考 `lua/core/settings.lua` 中可用键及其合法值。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  示例：

```lua
local settings = {}
settings["use_ssh"] = true
settings["colorscheme"] = "catppuccin"
return settings
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 切换配色主题（Colorscheme）

* 在 `user/settings.lua` 中修改 `colorscheme` 的值即可。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
  例如设为 `catppuccin-latte`。注意：`lualine` 的配色也会根据当前 colorscheme 自动变化。具体请查看 `lua/modules/configs/ui/lualine.lua` 中的 `custom_theme` 函数。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

所有修改完成后，需要 **重启 nvim** 才会生效。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

---

## 全局资源

### 颜色调色板（Palette）

此配置提供一个全局统一的调色板。可通过

```lua
require("modules.utils").get_palette({ <color_name> = <hex_value> }?)
```

来获取调色板。你也可以在 `settings.lua` 中覆盖特定颜色，或通过参数传入。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
颜色优先级为：预设颜色 < `settings.lua` 中定义的全局颜色 < 函数参数。全部可用颜色可查看源码。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 图标（Icons）

该配置还提供一套专用图标集。可通过

```lua
require("modules.utils.icons").get(category, add_space?)
```

来获取。可获得输入补全时的图标自动补全。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

---

## 操作手册

### 查找词（Find word）

…（页面中包含截图/图示） ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 区域操作（Region operation）

…（页面中包含截图/图示） ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

---

## 关于如何使用配色主题 Catppuccin

### 什么是 Catppuccin？

> Catppuccin 是一个社区驱动的柔和配色主题，旨在平衡低对比与高对比主题，提供 26 种视觉舒适颜色，白天可视、夜晚也不刺眼。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 基本用法

修改以下字段：

* `flavour`: 必填，可选 `latte`, `frappe`, `macchiato`, `mocha`。

  * `latte` 是明亮主题，其余皆为暗主题；其中 `mocha` 是在 v0.1 版本基础上调整过的。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `transparent_background`: 布尔值，若为 `true` 则禁用背景色。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `term_colors`: 布尔值，若为 `true` 则设置终端颜色（即 `g:terminal_color_0` 等）。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### Dim inactive（淡化非活动窗口）

* `enabled`: 布尔值，若为 `true` 则淡化非活动分割／窗口／缓冲区。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `shade`: 字符串，设置应应用于非活动窗口的阴影。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
* `percentage`: 数字 (0–1)，表示淡化比例。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 样式（Styles）

决定高亮组（highlighted groups）的样式，例如注释、函数、关键词、字符串、变量、属性、操作符、条件、循环、布尔值、数字、类型。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 插件集成（Integrations）

支持将 Catppuccin 应用于多个插件。要启用某个插件集成，只需将对应选项设置为 `true`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 自动编译功能（auto-compile）

> 由于 Catppuccin 高度可定制，其运行时可能较慢。它可预先计算配置并将结果存储在缓存目录：
> `vim.fn.stdpath("cache") .. "/catppuccin"`。可通过 `:lua print(vim.fn.stdpath("cache") .. "/catppuccin")` 查看具体路径。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])
> 该行为可被关闭／修改。注意：从 2022/7/10 起，Catppuccin 应能在 setup 表变更时自动重新编译，此功能无法禁用。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

### 高级功能

#### 自定义调色板

若对当前配色不满意，可修改调色板。例如修改 `mocha`。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 获取 Catppuccin 色值

```lua
local latte     = require("catppuccin.palettes").get_palette "latte"
local frappe    = require("catppuccin.palettes").get_palette "frappe"
local macchiato = require("catppuccin.palettes").get_palette "macchiato"
local mocha     = require("catppuccin.palettes").get_palette "mocha"

local colors    = require("catppuccin.palettes").get_palette()  -- 当前 flavour 的调色板
```

上述代码分别返回一个表 (table)，键为颜色名称，值为对应的 Hex 值。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 覆写高亮组

可覆盖全局或各 flavour 的高亮组，如：

```lua
require("catppuccin").setup({
  custom_highlights = function(cp)
    return {
      Comment              = { fg = cp.flamingo },
      ["@constant.builtin"] = { fg = cp.peach, style = {} },
      ["@comment"]          = { fg = cp.surface2, style = { "italic" } },
    }
  end,
})
```

各 flavour 覆盖示例：

```lua
highlight_overrides = {
  all      = function(cp) return { <hl_group> = { <fields> } } end,
  latte    = function(latte)    end,
  frappe   = function(frappe)   end,
  macchiato= function(macchiato)end,
  mocha    = function(mocha)    end,
}
```

举例：

```lua
local ucolors = require("catppuccin.utils.colors")
require("catppuccin").setup({
  highlight_overrides = {
    all = function(colors)
      return {
        NvimTreeNormal = { fg = colors.none },
        CmpBorder      = { fg = "#3E4145" },
      }
    end,
    latte = function(latte)
      return {
        Normal = { fg = ucolors.darken(latte.base, 0.7, latte.mantle) },
      }
    end,
    frappe = function(frappe)
      return {
        ["@comment"] = { fg = frappe.surface2, style = { "italic" } },
      }
    end,
    macchiato = function(macchiato)
      return {
        LineNr = { fg = macchiato.overlay1 },
      }
    end,
    mocha = function(mocha)
      return {
        Comment = { fg = mocha.flamingo },
      }
    end,
  },
})
```

此外，如果想在后续加载其他自定义高亮，可调用：

```lua
require("catppuccin.lib.highlighter").syntax({
  Comment = { fg = colors.surface0 },
})
```

> 注意：使用 `require("catppuccin.lib.highlighter").syntax()` 加载的高亮不会被预编译。与 `:highlight` 命令相比，此方式是**完全替换**定义。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 覆写颜色

可通过 `color_overrides` 从某行开始覆写颜色，如：

```lua
require("catppuccin").setup {
  color_overrides = {
    all = {
      text = "#FFFFFF",
    },
    latte = {
      base   = "#FF0000",
      mantle = "#242424",
      crust  = "#474747",
    },
    frappе  = {},
    macchiato = {},
    mocha     = {},
  },
}
```

([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

#### 想了解更多？

* 可访问 Catppuccin 官方仓库。 ([[GitHub](https://github.com/ayamir/nvimdots/wiki/Usage)][1])

---

### 译后说明

上述为 “Usage” 页面主要内容的 **中文翻译与整理**。如果你希望，我可以帮你 **生成完整 Markdown 格式**（含代码块、注释、链接）以便直接放入 READ-ME 或 wiki 使用。你看要不要？

[1]: https://github.com/ayamir/nvimdots/wiki/Usage "Usage · ayamir/nvimdots Wiki · GitHub"