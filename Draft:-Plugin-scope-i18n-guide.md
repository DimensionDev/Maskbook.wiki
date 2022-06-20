Write i18n translates in `packages/mask/src/plugins/<plugin-folder>/locales`.

Add i18n config in for the plugin in  `<ROOT>/.i18n-codegen.json` file, and execute `npx gulp i18n-codegen` for generating ts typing and runtime code, and do it once you add/remove translate keys in locale file.

Make sure the namespace is same to the id of the plugin. 

```diff
--- a/.i18n-codegen.json
+++ b/.i18n-codegen.json
@@ -239,6 +239,18 @@
                 "trans": "Translate",
                 "sourceMap": "inline"
             }
+        },
+        {
+            "input": "./packages/mask/src/plugins/<PluginFolder>/locales/en-US.json",
+            "output": "./packages/mask/src/plugins/<PluginFolder>/locales/i18n_generated",
+            "parser": { "type": "i18next", "contextSeparator": "$", "pluralSeparator": "_" },
+            "generator": {
+                "type": "i18next/react-hooks",
+                "hooks": "useI18N",
+                "namespace": "<id-of-the-plugin>",
+                "trans": "Translate",
+                "sourceMap": "inline"
+            }
         }
     ]
 } 

```

Register i18n for runtime by adding `i18n: languages` into `<PluginFolder>/base.ts`.

```diff
--- a/packages/mask/src/plugins/<PluginFolder>/index.ts
+++ b/packages/mask/src/plugins/<PluginFolder>/index.ts
@@ -1,5 +1,6 @@
 import { registerPlugin } from '@masknet/plugin-infra'
 import { base } from './base'
+import { languages } from './locales'

 registerPlugin({
     ...base,
@@ -13,4 +14,5 @@ registerPlugin({
         hotModuleReload: (hot) =>
             import.meta.webpackHot && import.meta.webpackHot.accept('./Worker', () => hot(import('./Worker'))),
     },
+    i18n: languages,
 }) 
```
