# esLInt的安装事项及解析

## selint安装时使用此命令可以选择生成的配置文件类型

```
npx eslint --init
```

![image-20230917163730102](../../ALL%20img/image-20230917163730102.png)



```json
'@typescript-eslint/consistent-type-definitions': ['error', 'interface'],
        '@typescript-eslint/no-explicit-any': 'off',
        '@typescript-eslint/explicit-module-boundary-types': 'off',
        '@typescript-eslint/ban-types': 'off',
        '@typescript-eslint/no-unused-vars': 'off',
        'vue/html-indent': [
            'error',
            4,
            {
                attribute: 1,
                baseIndent: 1,
                closeBracket: 0,
                alignAttributesVertically: true,
                ignores: [],
            },
        ],
```

这段配置是一个 ESLint 配置文件中的规则配置示例，它定义了一些 ESLint 规则以及它们的行为。让我为你解释每个规则：

1. `"@typescript-eslint/ban-ts-comment": "off"`：
   - 这个规则使用了 ESLint 插件 `@typescript-eslint` 中的 `ban-ts-comment` 规则。
   - `"off"` 表示禁用了此规则。也就是说，禁用了 TypeScript 注释的规则检查。通常，TypeScript 注释用于临时禁用或调整类型检查，而这个配置取消了对这种注释的检查。
2. `"no-undef": 0`：
   - 这是 ESLint 的内置规则 `no-undef` 的配置。
   - `0` 表示禁用了此规则。`no-undef` 规则用于检查未定义的变量。在这个配置中，此规则被禁用，意味着不会检查未定义的变量。
3. `"vue/multi-word-component-names": "off"`：
   - 这是 Vue.js 项目中的一个 Vue ESLint 规则 `vue/multi-word-component-names` 的配置。
   - `"off"` 表示禁用了此规则。此规则用于强制 Vue 单文件组件的组件名使用多个单词而不是驼峰命名。这个配置取消了对此规则的检查，允许使用单个单词的组件名。
4. `"@typescript-eslint/no-unused-vars": ["error"]`：
   - 这个规则使用了 `@typescript-eslint` 插件中的 `no-unused-vars` 规则。
   - `"error"` 表示启用了此规则并将其设置为 "error" 级别，表示未使用的变量将被标记为错误。
   - 这个规则用于检测 TypeScript 代码中的未使用变量。
5. `"vue/html-self-closing": ["error", {...}]`：
   - 这是 Vue.js 项目中的一个 Vue ESLint 规则 `vue/html-self-closing` 的配置。
   - `"error"` 表示启用了此规则并将其设置为 "error" 级别，表示 HTML 标签的自闭合规则将被视为错误。
   - 在后面的对象中提供了更详细的配置，指定了在何种情况下要求或禁止标签自闭合。例如，在此配置中，`html` 标签中的空白标签（`void` 类型）必须始终自闭合，普通标签（`normal` 类型）则不应自闭合。同时，`svg` 和 `math` 标签始终要求自闭合。

总之，这个配置文件中的规则定义了一系列 ESLint 规则以及它们的行为，用于在代码中进行静态分析和检查，以帮助开发者遵循代码规范和发现潜在的问题。这有助于确保代码的质量和可维护性。