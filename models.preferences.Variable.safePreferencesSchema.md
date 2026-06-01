# Variable: safePreferencesSchema

> `const` **safePreferencesSchema**: `ZodObject`\<\{ `biometricEnabled`: `ZodBoolean`; `discreteMode`: `ZodBoolean`; `notificationsEnabled`: `ZodBoolean`; `quickExitEnabled`: `ZodBoolean`; `selfDestructEnabled`: `ZodBoolean`; `silentMode`: `ZodBoolean`; `theme`: `ZodEnum`\<\[`"light"`, `"dark"`, `"system"`, `"colonthree"`, `"lightHighContrast"`, `"darkHighContrast"`\]\>; \}, `"strip"`, `ZodTypeAny`, \{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}, \{ `biometricEnabled`: `boolean`; `discreteMode`: `boolean`; `notificationsEnabled`: `boolean`; `quickExitEnabled`: `boolean`; `selfDestructEnabled`: `boolean`; `silentMode`: `boolean`; `theme`: `"light"` \| `"dark"` \| `"system"` \| `"colonthree"` \| `"lightHighContrast"` \| `"darkHighContrast"`; \}\>

Defined in: [models/preferences.ts:14](https://github.com/ml-sutton/haj-uni/blob/3f7c55059dd361e12e0aab4cbee581f0e1f6a849/models/preferences.ts#L14)

Zod schema for preferences stored without encryption (safe partition).
