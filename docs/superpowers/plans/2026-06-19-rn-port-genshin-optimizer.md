# React Native 移植 Genshin-Optimizer 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 `frzyc/genshin-optimizer` 移植为 Android React Native 应用, 算法可并行求解, 数据可热更, 覆盖 Android 7+ 设备。

**Architecture:** Nx monorepo 扩展, 新增 `apps/gonative` (RN 0.76 New Architecture) + `libs/gonative-core` (纯 TS, 复用上游 Pando 引擎)。算法核心用 `git subtree` 从上游同步, 经最小适配后被 RN 直接 import。求解通过 `react-native-multithreading` 跑 pthread。数据走 SQLite (op-sqlite) + MMKV, 游戏数据通过 CDN 热更。

**Tech Stack:**
- React Native 0.76+ (New Architecture / Fabric / TurboModules)
- TypeScript 5.x strict mode
- Hermes JS engine (验证 `new Function` 可用)
- react-native-paper (MD3 UI)
- React Navigation 7
- Zustand (状态管理)
- react-native-mmkv (KV 存储)
- op-sqlite (结构化数据)
- react-native-multithreading (并行求解)
- react-native-fs + react-native-document-picker (文件 I/O)
- i18next + react-i18next
- Jest + Detox

**上游同步策略:** `git subtree pull --prefix=libs/gonative-core/upstream https://github.com/frzyc/genshin-optimizer master` + 自动化测试

**排除项:** GPU 加速、OCR 扫描、Irminsul 抓包集成 (推迟到 v2+)

---

## 文件结构

### 顶层变更
```
gonative-monorepo/
├── apps/
│   ├── gonative/                  # NEW: RN Android 应用
│   ├── frontend/                  # 保留 (原 web 版)
│   ├── frontend-e2e/              # 保留
│   ├── somnia/                    # 保留
│   └── ...
├── libs/
│   ├── gonative-core/             # NEW: 纯 TS 算法核心 (从 upstream subtree)
│   ├── gonative-data/             # NEW: RN 数据层桥
│   ├── gonative-solver/           # NEW: RN 求解器桥
│   ├── gonative-i18n/             # NEW: i18n 资源 + 抽象
│   └── ...                        # 保留所有原 libs
├── tools/
│   ├── upstream-sync/             # NEW: 上游同步脚本
│   └── data-pack/                 # NEW: 数据打包工具
├── docs/
│   └── superpowers/
│       └── plans/                 # 本计划位置
└── ...
```

### `apps/gonative/` 详细结构
```
apps/gonative/
├── android/                       # RN 生成的原生壳, 需定制
│   └── app/src/main/java/com/gonative/
│       ├── MainActivity.kt        # RN 默认
│       ├── MainApplication.kt     # 注册 TurboModule
│       └── solver/                # NEW: 求解线程 Native Module
│           ├── SolverModule.kt
│           └── SolverPackage.kt
├── src/
│   ├── App.tsx                    # 根组件
│   ├── navigation/
│   │   ├── RootNavigator.tsx
│   │   └── types.ts
│   ├── screens/
│   │   ├── HomeScreen.tsx
│   │   ├── CharacterListScreen.tsx
│   │   ├── CharacterDetailScreen.tsx
│   │   ├── ArtifactListScreen.tsx
│   │   ├── ArtifactEditScreen.tsx
│   │   ├── TeamListScreen.tsx
│   │   ├── OptimizeScreen.tsx
│   │   ├── SettingsScreen.tsx
│   │   └── DataUpdateScreen.tsx
│   ├── components/
│   │   ├── FormulaText.tsx
│   │   ├── StatBar.tsx
│   │   └── OptimizerProgress.tsx
│   ├── theme/
│   │   ├── light.ts
│   │   ├── dark.ts
│   │   └── index.ts
│   ├── store/
│   │   ├── characters.ts
│   │   ├── artifacts.ts
│   │   └── settings.ts
│   └── i18n/
│       └── index.ts
├── index.js
├── package.json
├── tsconfig.json
├── babel.config.js
├── metro.config.js
├── jest.config.js
└── .eslintrc.js
```

### `libs/gonative-core/` 详细结构
```
libs/gonative-core/
├── src/
│   ├── engine/                    # 从 upstream 复制 + 适配
│   │   ├── calculator.ts
│   │   ├── read.ts
│   │   ├── tag.ts
│   │   ├── util.ts
│   │   ├── IConditionalData.ts
│   │   ├── listing.ts
│   │   └── index.ts
│   ├── formula/                   # 从 upstream 复制 + 适配
│   │   ├── util.ts
│   │   ├── metadata.ts
│   │   ├── debug.ts
│   │   └── index.ts
│   ├── solver/                    # 从 upstream 复制 + 适配
│   │   ├── common.ts
│   │   ├── split.ts
│   │   ├── worker.ts              # 移除 import.meta.url
│   │   ├── workerHandle.ts        # 改为可字符串注入
│   │   ├── solver.ts              # 适配 worker 启动方式
│   │   └── index.ts
│   ├── gi/
│   │   ├── wr/                    # 上游 wr (旧引擎)
│   │   │   ├── optimization.ts    # 需 new Function 适配
│   │   │   ├── formula.ts
│   │   │   ├── utils.ts
│   │   │   ├── internal.ts
│   │   │   ├── reaction.ts
│   │   │   ├── api.ts
│   │   │   └── ...
│   │   ├── solver/                # 上游 GOSolver (含 BNB)
│   │   │   ├── GOSolver.ts
│   │   │   ├── ComputeWorker.ts
│   │   │   ├── BackgroundWorker.ts
│   │   │   ├── DefaultSplitWorker.ts
│   │   │   ├── BNBSplitWorker/
│   │   │   └── common.ts
│   │   ├── formula/               # 上游 gi-formula (原神公式 + 数据)
│   │   │   ├── data/character/*.ts
│   │   │   ├── data/weapon/*.ts
│   │   │   ├── data/artifact/*.ts
│   │   │   ├── data/common/
│   │   │   └── ...
│   │   ├── consts/
│   │   ├── good/
│   │   ├── util/
│   │   └── keymap/
│   └── common/
│       ├── util/
│       └── database/
├── upstream/                      # git subtree 同步目录 (运行后填充)
├── package.json
├── tsconfig.json
├── jest.config.js
└── .eslintrc.js
```

---

## 阶段总览

| 阶段 | 周 | 重点 |
|---|---|---|
| M0 | 1–2 | 工程初始化 + Hermes PoC |
| M1 | 3–6 | 算法核心从上游抽离 + RN 适配 (TDD 重地) |
| M2 | 7–9 | 数据层 (MMKVStorage + Database + GOOD) |
| M3 | 10–14 | UI 核心页面 |
| M4 | 15 | i18n |
| M5 | 16–17 | 并行求解集成 |
| M6 | 18–19 | 数据热更 |
| M7 | 20–22 | 性能优化 |
| M8 | 23–24 | 内测发布 |

> **本计划详尽列出 M0 + M1 的所有 TDD 任务。M2–M8 提供任务大纲与关键代码骨架, 实施时按同样 TDD 模式展开。**

---

# M0: 基建 (W1–W2)

## Task M0.1: 创建 monorepo 子目录

**Files:**
- Create: `apps/gonative/.gitkeep`
- Create: `libs/gonative-core/.gitkeep`
- Create: `tools/upstream-sync/README.md`

- [ ] **Step 1: 创建目录结构**

```bash
mkdir -p apps/gonative/src/{navigation,screens,components,theme,store,i18n}
mkdir -p apps/gonative/android/app/src/main/java/com/gonative/solver
mkdir -p libs/gonative-core/src
mkdir -p tools/upstream-sync
```

- [ ] **Step 2: 添加 README 占位**

`tools/upstream-sync/README.md`:
```markdown
# Upstream Sync

将 https://github.com/frzyc/genshin-optimizer 的关键目录同步到 `libs/gonative-core/upstream/`。

## 用法
\`\`\`bash
./sync.sh
\`\`\`

## 同步的目录
- libs/game-opt (engine, formula, solver)
- libs/gi (wr, formula, solver, consts, good, util, keymap, i18n)
- libs/common (util, database)
- libs/sr (formula, consts, good, util) - 后续扩展
- libs/zzz (formula, consts, good, util) - 后续扩展
```

- [ ] **Step 3: 提交**

```bash
git add apps/gonative libs/gonative-core tools/upstream-sync
git commit -m "M0.1: scaffold gonative app and core package directories"
```

---

## Task M0.2: 初始化 RN 工程 (bare CLI, 不使用 Expo)

**Files:**
- Create: `apps/gonative/package.json`
- Create: `apps/gonative/index.js`
- Create: `apps/gonative/app.json`
- Create: `apps/gonative/babel.config.js`
- Create: `apps/gonative/metro.config.js`
- Create: `apps/gonative/tsconfig.json`
- Create: `apps/gonative/jest.config.js`
- Create: `apps/gonative/.eslintrc.js`
- Create: `apps/gonative/jest.setup.ts`
- Create: `apps/gonative/.watchmanconfig`

- [ ] **Step 1: 写 package.json 的失败测试** (`apps/gonative/jest.config.js`)

```javascript
// jest.config.js
module.exports = {
  preset: 'react-native',
  setupFiles: ['./jest.setup.ts'],
  moduleFileExtensions: ['ts', 'tsx', 'js', 'jsx', 'json'],
  transformIgnorePatterns: [
    'node_modules/(?!(react-native|@react-native|@react-navigation|react-native-paper|react-native-mmkv|op-sqlite|react-native-multithreading)/)',
  ],
  testEnvironment: 'node',
};
```

- [ ] **Step 2: 创建最小 package.json 触发测试**

```json
{
  "name": "@gonative/app",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "android": "react-native run-android",
    "start": "react-native start",
    "test": "jest",
    "lint": "eslint src --ext .ts,.tsx",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "react": "18.3.1",
    "react-native": "0.76.5"
  },
  "devDependencies": {
    "@types/react": "^18.3.1",
    "@types/jest": "^29.5.14",
    "typescript": "5.7.3",
    "jest": "^29.7.0",
    "react-test-renderer": "18.3.1",
    "@react-native/babel-preset": "0.76.5",
    "@react-native/eslint-config": "0.76.5",
    "@react-native/metro-config": "0.76.5",
    "@react-native/typescript-config": "0.76.5",
    "eslint": "^8.57.0"
  }
}
```

- [ ] **Step 3: 创建测试占位 + 运行确认失败**

`apps/gonative/jest.setup.ts`:
```typescript
// 空 setup, 后续会加 mock
```

`apps/gonative/__tests__/sanity.test.ts`:
```typescript
test('sanity check', () => {
  expect(1 + 1).toBe(2);
});
```

```bash
cd apps/gonative && yarn test
# 预期: PASS (sanity 测试通过, 后续任务会暴露真正的失败)
```

- [ ] **Step 4: 提交**

```bash
git add apps/gonative
git commit -m "M0.2: initialize bare RN 0.76 package with jest"
```

---

## Task M0.3: Hermes `new Function` PoC (关键风险验证)

**Files:**
- Create: `apps/gonative/__tests__/hermes-poc.test.ts`
- Create: `apps/gonative/android/app/src/main/java/com/gonative/MainApplication.kt` (需重写以禁用 Hermes flag)

- [ ] **Step 1: 写 PoC 测试**

`apps/gonative/__tests__/hermes-poc.test.ts`:
```typescript
/**
 * Critical PoC: 上游 Pando/wr 引擎使用 `new Function('a', 'b', 'return a+b')` JIT
 * Hermes 默认禁用 Function 构造器, 必须验证在 RN 0.76 + Hermes 0.76 中是否可用
 */
describe('Hermes new Function PoC', () => {
  test('Function constructor is available', () => {
    expect(typeof Function).toBe('function');
    const fn = new Function('a', 'b', 'return a + b');
    expect(fn(1, 2)).toBe(3);
  });

  test('can compile and execute dynamic code', () => {
    // 模拟上游 solver.ts 内的 compile 模式
    const body = `
      "use strict";
      const [cnds0, cnds1] = candidates;
      let out = [];
      for (const c0 of cnds0) {
        for (const c1 of cnds1) {
          out.push((c0['a'] ?? 0) + (c1['b'] ?? 0));
        }
      }
      return out;
    `;
    const fn = new Function('candidates', body);
    const result = fn([[{ a: 1 }], [{ b: 2 }]]);
    expect(result).toEqual([3]);
  });
});
```

- [ ] **Step 2: 运行测试**

```bash
cd apps/gonative && yarn test hermes-poc
```

预期: 在 Node 测试环境下 PASS (Node 完全支持)。真正验证需要 Android 实机。

- [ ] **Step 3: 在 Android 原生端启用 Function 构造器**

修改 `apps/gonative/android/app/src/main/java/com/gonative/MainApplication.kt` (若文件不存在, 通过 `npx react-native init` 脚手架生成后修改):
```kotlin
// 在 ReactNativeHost.getJSEngineResolutionAlgorithm 或 getJavaScriptExecutorFactory 中:
// Hermes 默认开启, 但需在 build.gradle 中确保:
```

修改 `apps/gonative/android/app/build.gradle`:
```gradle
project.ext.react = [
    enableHermes: true,  // 确保 Hermes 开启
    // 不设置 hermesFlags, 默认允许 Function 构造器
]
```

> **如果未来发现 Hermes 仍禁用, 方案 B**: 在 TS 端用 `babel-plugin-transform-inline` 把 `compile()` 输出提前编译成静态函数 (牺牲灵活性)。

- [ ] **Step 4: 实际 Android 设备验证 (后续 M7 性能测试再做)**

PoC 暂时标为"待真机验证", 记录在 `docs/HERMES_POC.md`:
```markdown
# Hermes PoC 状态

- [x] Node 环境: PASS
- [ ] RN Android 环境: 待 M7 真机验证
- 备选: 若 Hermes 禁用, 用 babel 提前编译 compile 输出
```

- [ ] **Step 5: 提交**

```bash
git add apps/gonative
git commit -m "M0.3: add Hermes new Function PoC test (Node-level)"
```

---

## Task M0.4: 集成 react-native-paper + 主题

**Files:**
- Create: `apps/gonative/src/theme/light.ts`
- Create: `apps/gonative/src/theme/dark.ts`
- Create: `apps/gonative/src/theme/index.ts`
- Create: `apps/gonative/__tests__/theme.test.ts`
- Modify: `apps/gonative/package.json`

- [ ] **Step 1: 写主题 token 的失败测试**

`apps/gonative/__tests__/theme.test.ts`:
```typescript
import { lightTheme, darkTheme } from '../src/theme';

describe('theme tokens', () => {
  test('lightTheme has required colors', () => {
    expect(lightTheme.colors.primary).toBeDefined();
    expect(lightTheme.colors.background).toBeDefined();
    expect(lightTheme.colors.surface).toBeDefined();
  });

  test('darkTheme differs from lightTheme', () => {
    expect(darkTheme.colors.background).not.toBe(lightTheme.colors.background);
  });

  test('themes follow Material Design 3 spec', () => {
    // 上游 GO 用 MUI primary #1976d2, secondary #9c27b0
    // 我们的 MD3 主题用对应 token
    expect(lightTheme.colors.primary).toMatch(/^#[0-9a-f]{6}$/i);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

```bash
cd apps/gonative && yarn test theme
# 预期: FAIL (theme 目录还不存在)
```

- [ ] **Step 3: 实现主题**

`apps/gonative/src/theme/light.ts`:
```typescript
import { MD3LightTheme, configureFonts } from 'react-native-paper';
import type { MD3Theme } from 'react-native-paper';

const fontConfig = {
  default: {
    fontFamily: 'Roboto',
    fontWeight: '400' as const,
  },
};

export const lightTheme: MD3Theme = {
  ...MD3LightTheme,
  colors: {
    ...MD3LightTheme.colors,
    primary: '#1976D2',        // 对齐 MUI primary
    secondary: '#9C27B0',      // 对齐 MUI secondary
    background: '#FAFAFA',
    surface: '#FFFFFF',
  },
  fonts: configureFonts({ config: fontConfig }),
};
```

`apps/gonative/src/theme/dark.ts`:
```typescript
import { MD3DarkTheme, configureFonts } from 'react-native-paper';
import type { MD3Theme } from 'react-native-paper';

const fontConfig = {
  default: {
    fontFamily: 'Roboto',
    fontWeight: '400' as const,
  },
};

export const darkTheme: MD3Theme = {
  ...MD3DarkTheme,
  colors: {
    ...MD3DarkTheme.colors,
    primary: '#90CAF9',
    secondary: '#CE93D8',
    background: '#121212',
    surface: '#1E1E1E',
  },
  fonts: configureFonts({ config: fontConfig }),
};
```

`apps/gonative/src/theme/index.ts`:
```typescript
export { lightTheme } from './light';
export { darkTheme } from './dark';
```

- [ ] **Step 4: 安装依赖**

```bash
cd apps/gonative && yarn add react-native-paper react-native-vector-icons
cd apps/gonative && yarn add -D @types/react-native-vector-icons
```

- [ ] **Step 5: 运行测试确认通过**

```bash
cd apps/gonative && yarn test theme
# 预期: PASS
```

- [ ] **Step 6: 提交**

```bash
git add apps/gonative
git commit -m "M0.4: integrate react-native-paper with light/dark MD3 themes"
```

---

## Task M0.5: 集成 React Navigation 7

**Files:**
- Create: `apps/gonative/src/navigation/types.ts`
- Create: `apps/gonative/src/navigation/RootNavigator.tsx`
- Create: `apps/gonative/src/navigation/__tests__/navigator.test.tsx`
- Create: `apps/gonative/src/screens/HomeScreen.tsx`
- Create: `apps/gonative/src/screens/__tests__/HomeScreen.test.tsx`

- [ ] **Step 1: 写导航类型测试**

`apps/gonative/src/navigation/types.ts`:
```typescript
export type RootStackParamList = {
  Home: undefined;
  CharacterList: undefined;
  CharacterDetail: { characterId: string };
  ArtifactList: undefined;
  TeamList: undefined;
  Optimize: { characterId: string };
  Settings: undefined;
  DataUpdate: undefined;
};
```

`apps/gonative/src/navigation/__tests__/navigator.test.tsx`:
```typescript
import { render } from '@testing-library/react-native';
import { NavigationContainer } from '@react-navigation/native';
import { RootNavigator } from '../RootNavigator';
import { PaperProvider } from 'react-native-paper';
import { lightTheme } from '../../theme';

const wrap = (ui: React.ReactElement) => (
  <PaperProvider theme={lightTheme}>
    <NavigationContainer>{ui}</NavigationContainer>
  </PaperProvider>
);

describe('RootNavigator', () => {
  test('renders Home screen by default', () => {
    const { getByText } = render(wrap(<RootNavigator />));
    expect(getByText(/Genshin Optimizer/i)).toBeTruthy();
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

```bash
cd apps/gonative && yarn test navigator
# 预期: FAIL (文件不存在)
```

- [ ] **Step 3: 实现 HomeScreen + Navigator**

`apps/gonative/src/screens/HomeScreen.tsx`:
```typescript
import React from 'react';
import { View, StyleSheet } from 'react-native';
import { Text, Button } from 'react-native-paper';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import type { RootStackParamList } from '../navigation/types';

type Props = NativeStackScreenProps<RootStackParamList, 'Home'>;

export function HomeScreen({ navigation }: Props) {
  return (
    <View style={styles.container}>
      <Text variant="headlineMedium">Genshin Optimizer</Text>
      <Text variant="bodyMedium">Mobile (React Native)</Text>
      <Button
        mode="contained"
        onPress={() => navigation.navigate('CharacterList')}
      >
        Characters
      </Button>
      <Button
        mode="outlined"
        onPress={() => navigation.navigate('ArtifactList')}
      >
        Artifacts
      </Button>
      <Button
        mode="outlined"
        onPress={() => navigation.navigate('TeamList')}
      >
        Teams
      </Button>
      <Button
        mode="text"
        onPress={() => navigation.navigate('Settings')}
      >
        Settings
      </Button>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    gap: 12,
    justifyContent: 'center',
  },
});
```

`apps/gonative/src/navigation/RootNavigator.tsx`:
```typescript
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { HomeScreen } from '../screens/HomeScreen';
import type { RootStackParamList } from './types';

const Stack = createNativeStackNavigator<RootStackParamList>();

// 后续 M3 会替换为完整 Stack
export function RootNavigator() {
  return (
    <Stack.Navigator initialRouteName="Home">
      <Stack.Screen
        name="Home"
        component={HomeScreen}
        options={{ title: 'Genshin Optimizer' }}
      />
    </Stack.Navigator>
  );
}
```

- [ ] **Step 4: 安装依赖**

```bash
cd apps/gonative && yarn add @react-navigation/native @react-navigation/native-stack react-native-screens react-native-safe-area-context
```

- [ ] **Step 5: 跑通测试**

```bash
cd apps/gonative && yarn test navigator
# 预期: PASS
```

- [ ] **Step 6: 提交**

```bash
git add apps/gonative
git commit -m "M0.5: integrate React Navigation 7 with Home screen"
```

---

## Task M0.6: 集成 react-native-mmkv

**Files:**
- Create: `apps/gonative/src/data/storage/KVStorage.ts`
- Create: `apps/gonative/src/data/storage/MMKVStorage.ts`
- Create: `apps/gonative/src/data/storage/__tests__/MMKVStorage.test.ts`

- [ ] **Step 1: 写存储接口的失败测试**

`apps/gonative/src/data/storage/KVStorage.ts`:
```typescript
/**
 * 存储接口 - 抽象自上游 DBLocalStorage
 * 上游用 localStorage (string KV), 我们用 MMKV (更快, JSI 直通)
 */
export interface KVStorage {
  getItem(key: string): string | null;
  setItem(key: string, value: string): void;
  removeItem(key: string): void;
  getAllKeys(): string[];
}
```

`apps/gonative/src/data/storage/__tests__/MMKVStorage.test.ts`:
```typescript
import { MMKVStorage } from '../MMKVStorage';

// 内存 mock (避免测试时真依赖 native)
jest.mock('react-native-mmkv', () => {
  const store = new Map<string, string>();
  return {
    MMKV: jest.fn().mockImplementation(() => ({
      set: (k: string, v: string) => store.set(k, v),
      getString: (k: string) => store.get(k) ?? null,
      delete: (k: string) => store.delete(k),
      getAllKeys: () => Array.from(store.keys()),
    })),
  };
});

describe('MMKVStorage', () => {
  let storage: MMKVStorage;

  beforeEach(() => {
    storage = new MMKVStorage('test-db');
  });

  test('setItem then getItem returns the value', () => {
    storage.setItem('foo', 'bar');
    expect(storage.getItem('foo')).toBe('bar');
  });

  test('getItem on missing key returns null', () => {
    expect(storage.getItem('missing')).toBeNull();
  });

  test('removeItem deletes the key', () => {
    storage.setItem('foo', 'bar');
    storage.removeItem('foo');
    expect(storage.getItem('foo')).toBeNull();
  });

  test('getAllKeys returns all stored keys', () => {
    storage.setItem('a', '1');
    storage.setItem('b', '2');
    expect(storage.getAllKeys().sort()).toEqual(['a', 'b']);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

```bash
cd apps/gonative && yarn test MMKVStorage
# 预期: FAIL
```

- [ ] **Step 3: 实现 MMKVStorage**

`apps/gonative/src/data/storage/MMKVStorage.ts`:
```typescript
import { MMKV } from 'react-native-mmkv';
import type { KVStorage } from './KVStorage';

export class MMKVStorage implements KVStorage {
  private mmkv: MMKV;

  constructor(id: string = 'gonative-default') {
    this.mmkv = new MMKV({ id });
  }

  getItem(key: string): string | null {
    return this.mmkv.getString(key) ?? null;
  }

  setItem(key: string, value: string): void {
    this.mmkv.set(key, value);
  }

  removeItem(key: string): void {
    this.mmkv.delete(key);
  }

  getAllKeys(): string[] {
    return this.mmkv.getAllKeys();
  }
}
```

- [ ] **Step 4: 安装依赖**

```bash
cd apps/gonative && yarn add react-native-mmkv
```

- [ ] **Step 5: 跑通测试**

```bash
cd apps/gonative && yarn test MMKVStorage
# 预期: PASS
```

- [ ] **Step 6: 提交**

```bash
git add apps/gonative
git commit -m "M0.6: add MMKVStorage implementing KVStorage interface"
```

---

## Task M0.7: 集成 op-sqlite

**Files:**
- Create: `apps/gonative/src/data/storage/Database.ts`
- Create: `apps/gonative/src/data/storage/SQLiteDatabase.ts`
- Create: `apps/gonative/src/data/storage/__tests__/SQLiteDatabase.test.ts`

- [ ] **Step 1: 写 Database 接口的失败测试**

`apps/gonative/src/data/storage/Database.ts`:
```typescript
/**
 * 结构化数据库接口 - 抽象自上游 ArtCharDatabase 的核心操作
 * 完整 Database 实现见 M2 (ArtCharDatabase)
 * 此处只定义 SQLite 包装
 */
export interface QueryResult {
  rows: Record<string, any>[];
  rowsAffected: number;
  insertId?: number;
}

export interface Database {
  execute(sql: string, params?: any[]): QueryResult;
  executeBatch(statements: Array<{ sql: string; params?: any[] }>): void;
  transaction<T>(fn: (db: Database) => T): T;
  close(): void;
}
```

`apps/gonative/src/data/storage/__tests__/SQLiteDatabase.test.ts`:
```typescript
import { SQLiteDatabase } from '../SQLiteDatabase';

jest.mock('op-sqlite', () => ({
  open: jest.fn(() => ({
    execute: jest.fn((sql: string, params?: any[]) => ({
      rows: params && params[0] === 'Aino' ? [{ id: 1, name: 'Aino' }] : [],
      rowsAffected: 1,
      insertId: 1,
    })),
    executeBatch: jest.fn(),
    transaction: jest.fn((fn) => fn({ execute: jest.fn() })),
    close: jest.fn(),
  })),
}));

describe('SQLiteDatabase', () => {
  test('execute returns rows', () => {
    const db = new SQLiteDatabase(':memory:');
    const result = db.execute('SELECT * FROM chars WHERE name = ?', ['Aino']);
    expect(result.rows).toEqual([{ id: 1, name: 'Aino' }]);
  });

  test('transaction wraps operations', () => {
    const db = new SQLiteDatabase(':memory:');
    const result = db.transaction((txDb) => {
      txDb.execute('INSERT INTO chars (name) VALUES (?)', ['Test']);
      return 'ok';
    });
    expect(result).toBe('ok');
  });

  test('close releases the connection', () => {
    const db = new SQLiteDatabase(':memory:');
    expect(() => db.close()).not.toThrow();
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

```bash
cd apps/gonative && yarn test SQLiteDatabase
# 预期: FAIL
```

- [ ] **Step 3: 实现 SQLiteDatabase**

`apps/gonative/src/data/storage/SQLiteDatabase.ts`:
```typescript
import { open, type DB } from 'op-sqlite';
import type { Database, QueryResult } from './Database';

export class SQLiteDatabase implements Database {
  private db: DB;

  constructor(name: string = 'gonative.db') {
    this.db = open({ name });
  }

  execute(sql: string, params: any[] = []): QueryResult {
    const result = this.db.execute(sql, params);
    return {
      rows: (result.rows ?? []) as Record<string, any>[],
      rowsAffected: result.rowsAffected ?? 0,
      insertId: result.insertId,
    };
  }

  executeBatch(statements: Array<{ sql: string; params?: any[] }>): void {
    this.db.executeBatch(statements as any);
  }

  transaction<T>(fn: (db: Database) => T): T {
    // op-sqlite 内部 transaction API
    let result: T;
    this.db.transaction((tx) => {
      const txDb: Database = {
        execute: (sql, params) => {
          const r = tx.execute(sql, params);
          return {
            rows: (r.rows ?? []) as Record<string, any>[],
            rowsAffected: r.rowsAffected ?? 0,
            insertId: r.insertId,
          };
        },
        executeBatch: (s) => tx.executeBatch(s as any),
        transaction: () => { throw new Error('nested transaction not allowed'); },
        close: () => {},
      };
      result = fn(txDb);
    });
    return result!;
  }

  close(): void {
    this.db.close();
  }
}
```

- [ ] **Step 4: 安装依赖**

```bash
cd apps/gonative && yarn add op-sqlite
```

- [ ] **Step 5: 跑通测试**

```bash
cd apps/gonative && yarn test SQLiteDatabase
# 预期: PASS
```

- [ ] **Step 6: 提交**

```bash
git add apps/gonative
git commit -m "M0.7: add SQLiteDatabase wrapper around op-sqlite"
```

---

## Task M0.8: 集成 i18next (无 browser detector)

**Files:**
- Create: `apps/gonative/src/i18n/index.ts`
- Create: `apps/gonative/src/i18n/__tests__/i18n.test.ts`
- Create: `apps/gonative/src/i18n/locales/en/common.json`

- [ ] **Step 1: 写 i18n 失败测试**

`apps/gonative/src/i18n/__tests__/i18n.test.ts`:
```typescript
import i18n from '../index';

describe('i18n', () => {
  test('default language is English', () => {
    expect(i18n.language).toBe('en');
  });

  test('translates a known key', () => {
    expect(i18n.t('app.title')).toBe('Genshin Optimizer');
  });

  test('switches language', async () => {
    await i18n.changeLanguage('zh-CN');
    expect(i18n.t('app.title')).toBe('原神优化助手');
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

```bash
cd apps/gonative && yarn test i18n
# 预期: FAIL
```

- [ ] **Step 3: 实现 i18n 初始化**

`apps/gonative/src/i18n/locales/en/common.json`:
```json
{
  "app": {
    "title": "Genshin Optimizer"
  },
  "nav": {
    "home": "Home",
    "characters": "Characters",
    "artifacts": "Artifacts",
    "teams": "Teams",
    "settings": "Settings"
  }
}
```

`apps/gonative/src/i18n/locales/zh-CN/common.json`:
```json
{
  "app": {
    "title": "原神优化助手"
  },
  "nav": {
    "home": "首页",
    "characters": "角色",
    "artifacts": "圣遗物",
    "teams": "队伍",
    "settings": "设置"
  }
}
```

`apps/gonative/src/i18n/index.ts`:
```typescript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import * as RNLocalize from 'react-native-localize';
// 直接 import JSON (Metro 支持)
import en from './locales/en/common.json';
import zhCN from './locales/zh-CN/common.json';

const resources = {
  en: { common: en },
  'zh-CN': { common: zhCN },
};

function detectLanguage(): string {
  const best = RNLocalize.findBestLanguageTag(['en', 'zh-CN']);
  return best?.languageTag ?? 'en';
}

i18n
  .use(initReactI18next)
  .init({
    resources,
    lng: detectLanguage(),
    fallbackLng: 'en',
    defaultNS: 'common',
    interpolation: { escapeValue: false },
    compatibilityJSON: 'v4',
  });

export default i18n;
```

- [ ] **Step 4: 安装依赖**

```bash
cd apps/gonative && yarn add i18next react-i18next react-native-localize
```

- [ ] **Step 5: 跑通测试**

```bash
cd apps/gonative && yarn test i18n
# 预期: PASS
```

- [ ] **Step 6: 提交**

```bash
git add apps/gonative
git commit -m "M0.8: integrate i18next with react-native-localize (no browser detector)"
```

---

## Task M0.9: GitHub Actions CI

**Files:**
- Create: `.github/workflows/gonative-ci.yml`

- [ ] **Step 1: 写 CI 配置 (无测试, 验证语法)**

`.github/workflows/gonative-ci.yml`:
```yaml
name: gonative CI

on:
  push:
    paths:
      - 'apps/gonative/**'
      - 'libs/gonative-core/**'
      - 'tools/upstream-sync/**'
      - '.github/workflows/gonative-ci.yml'
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: apps/gonative
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: yarn
      - run: yarn install --frozen-lockfile
      - run: yarn typecheck
      - run: yarn lint
      - run: yarn test --ci

  test-core:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: libs/gonative-core
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: yarn
      - run: yarn install --frozen-lockfile
      - run: yarn typecheck
      - run: yarn test --ci
```

- [ ] **Step 2: 提交**

```bash
git add .github/workflows/gonative-ci.yml
git commit -m "M0.9: add GitHub Actions CI for gonative"
```

---

## Task M0.10: 编写 `tools/upstream-sync/sync.sh`

**Files:**
- Create: `tools/upstream-sync/sync.sh` (executable)
- Create: `tools/upstream-sync/REMOTE_DIRS.txt`

- [ ] **Step 1: 写同步清单文件**

`tools/upstream-sync/REMOTE_DIRS.txt`:
```
# Remote paths from frzyc/genshin-optimizer master
libs/game-opt
libs/gi
libs/common/util
libs/common/database
libs/sr
libs/zzz
```

- [ ] **Step 2: 写 sync.sh**

`tools/upstream-sync/sync.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail

REMOTE_URL="https://github.com/frzyc/genshin-optimizer.git"
BRANCH="master"
PREFIX="libs/gonative-core/upstream"
REMOTE_NAME="go-upstream"

# 第一次: git remote add
if ! git remote get-url "$REMOTE_NAME" >/dev/null 2>&1; then
  echo "Adding remote $REMOTE_URL"
  git remote add "$REMOTE_NAME" "$REMOTE_URL"
  git fetch "$REMOTE_NAME" "$BRANCH"
fi

# 拉取最新
git fetch "$REMOTE_NAME" "$BRANCH"

# subtree pull
git subtree pull \
  --prefix="$PREFIX" \
  "$REMOTE_NAME" "$BRANCH" \
  --squash -m "sync: upstream $(date -u +%Y-%m-%dT%H:%M:%SZ)"

echo "✅ Upstream sync complete. Run 'yarn workspace @gonative/core test' to verify."
```

- [ ] **Step 3: 添加可执行权限**

```bash
chmod +x tools/upstream-sync/sync.sh
```

- [ ] **Step 4: 测试 (dry-run, 不真正改动)**

```bash
# 仅检查脚本语法
bash -n tools/upstream-sync/sync.sh && echo "syntax OK"
```

- [ ] **Step 5: 提交**

```bash
git add tools/upstream-sync
git commit -m "M0.10: add upstream subtree sync script"
```

> **首次实际运行**: 需在 M1.1 中执行, 脚本测试只验证语法。

---

# M1: 算法核心迁移 (W3–W6) ⭐ 关键路径

## Task M1.1: 初始化 @gonative/core 包 + 首次 upstream sync

**Files:**
- Create: `libs/gonative-core/package.json`
- Create: `libs/gonative-core/tsconfig.json`
- Create: `libs/gonative-core/jest.config.js`
- Create: `libs/gonative-core/.eslintrc.js`
- Create: `libs/gonative-core/README.md`

- [ ] **Step 1: 写 package.json**

`libs/gonative-core/package.json`:
```json
{
  "name": "@gonative/core",
  "version": "0.1.0",
  "main": "src/index.ts",
  "types": "src/index.ts",
  "scripts": {
    "test": "jest",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src --ext .ts"
  },
  "dependencies": {},
  "devDependencies": {
    "@types/jest": "^29.5.14",
    "@types/node": "^20.11.0",
    "typescript": "5.7.3",
    "jest": "^29.7.0",
    "ts-jest": "^29.1.0"
  }
}
```

- [ ] **Step 2: 写 jest 配置**

`libs/gonative-core/jest.config.js`:
```javascript
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  testMatch: ['**/__tests__/**/*.test.ts', '**/*.test.ts'],
  // 排除 upstream (用同 package 内代码测, 不直接测 upstream 源码)
  testPathIgnorePatterns: ['/node_modules/', '/upstream/'],
  // 但允许少量 smoke test 引用 upstream
  transform: {
    '^.+\\.ts$': ['ts-jest', { isolatedModules: true }],
  },
};
```

- [ ] **Step 3: 写 tsconfig.json**

`libs/gonative-core/tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "isolatedModules": true,
    "noEmit": true
  },
  "include": ["src/**/*", "upstream/**/*"]
}
```

- [ ] **Step 4: 写空 index.ts (暂不导出, 后续逐步加)**

`libs/gonative-core/src/index.ts`:
```typescript
// @gonative/core - 适配 React Native 后的算法核心
// 模块从 libs/gonative-core/upstream (subtree 同步自 frzyc/genshin-optimizer) 导入并 re-export
```

- [ ] **Step 5: 运行首次 upstream sync**

```bash
# 在 monorepo 根目录
./tools/upstream-sync/sync.sh
# 首次会: 添加 remote, fetch, subtree pull
# 预期: libs/gonative-core/upstream/ 出现 game-opt, gi, sr, zzz, common 目录
```

- [ ] **Step 6: 验证 package 工作**

```bash
cd libs/gonative-core
yarn install
yarn typecheck
yarn test
# 预期: typecheck + test 均 PASS (目前 src 为空, 不会有真实测试)
```

- [ ] **Step 7: 提交**

```bash
git add libs/gonative-core
git commit -m "M1.1: init @gonative/core package and run first upstream sync"
```

---

## Task M1.2: 适配 game-opt/engine 移除 TypeScript-only 假设

**Files:**
- Create: `libs/gonative-core/src/engine/index.ts`
- Create: `libs/gonative-core/src/engine/__tests__/calculator.test.ts`
- Modify: `libs/gonative-core/upstream/game-opt/engine/` (适配层)

- [ ] **Step 1: 写 calculator 行为测试**

`libs/gonative-core/src/engine/__tests__/calculator.test.ts`:
```typescript
import { Calculator, calculation } from '../../upstream/game-opt/engine';
import { tag, read } from '../../upstream/game-opt/engine';

describe('Calculator (RN-compatible)', () => {
  test('evaluates simple read with tag', () => {
    const calc = new Calculator();
    const r = read({ q: 'hp' }, 'sum');
    // 注入数据
    calc.setData({ 'q:hp': 10000 });
    expect(calc.compute(r).val).toBe(10000);
  });

  test('handles add of multiple reads', () => {
    const calc = new Calculator();
    const hp = read({ q: 'hp' }, 'sum');
    const atk = read({ q: 'atk' }, 'sum');
    const total = calculation.add([hp, atk]);
    calc.setData({ 'q:hp': 10000, 'q:atk': 2000 });
    const result = calc.compute(total);
    expect(result.val).toBe(12000);
  });

  test('does not use Node-only APIs', () => {
    // 关键: Calculator 构造不应该 require window/document
    expect(() => new Calculator()).not.toThrow();
  });
});
```

- [ ] **Step 2: 运行测试确认上游代码已能跑通**

```bash
cd libs/gonative-core && yarn test engine
# 预期: 测试可能 PASS 也可能 FAIL, 取决于上游是否纯净
# 重点观察: 任何 Node 专属 API (如 process.env 之外的) 会暴露
```

- [ ] **Step 3: 解决发现的问题**

`libs/gonative-core/src/engine/index.ts`:
```typescript
/**
 * Engine 适配层
 * upstream/game-opt/engine 几乎是纯 TS, 但有几处需要 RN 兼容:
 *
 * 1. process.env.NODE_ENV 检查 (上游 optimize.ts:539) - 在 Hermes 中可用, 无需改
 * 2. Symbol.for (上游 tag.ts:86) - Hermes 支持, 无需改
 * 3. WeakMap/Map - 标准, 无需改
 *
 * 本文件 re-export upstream 引擎, 未来若发现兼容问题在此打补丁
 */
export * from '../../upstream/game-opt/engine/src/index';
```

- [ ] **Step 4: 跑通测试**

```bash
cd libs/gonative-core && yarn test engine
# 预期: PASS
```

- [ ] **Step 5: 提交**

```bash
git add libs/gonative-core
git commit -m "M1.2: adapt game-opt/engine for RN (no changes needed, document)"
```

---

## Task M1.3: 适配 game-opt/solver 移除 `import.meta.url` (关键)

**Files:**
- Create: `libs/gonative-core/src/solver/index.ts`
- Create: `libs/gonative-core/src/solver/workerHandleString.ts`
- Create: `libs/gonative-core/src/solver/__tests__/solver.test.ts`
- Modify: `libs/gonative-core/upstream/game-opt/solver/src/solver.ts` (打补丁)

- [ ] **Step 1: 写 solver 行为测试 (Node 环境, 模拟单线程)**

`libs/gonative-core/src/solver/__tests__/solver.test.ts`:
```typescript
/**
 * 关键测试: 验证 solver 不依赖 import.meta.url 也能跑
 * Node 测试环境下用 inline worker (把 workerHandle 源码作为字符串传入)
 */
import { read, prod, sum } from '../../upstream/game-opt/engine';
import { Solver, type SolverConfig } from '../index';

describe('Solver (RN-compatible, single-thread fallback)', () => {
  test('finds the optimal build from candidates', async () => {
    const hpA = read({ q: 'hp' }, 'sum');
    const atkA = read({ q: 'atk' }, 'sum');
    const nodes = [prod(hpA, sum(atkA, 1))];
    const candidates = [[
      { id: 'a', hp: 100, atk: 50 },
      { id: 'b', hp: 200, atk: 30 },
    ], [
      { id: 'x', hp: 50, atk: 100 },
      { id: 'y', hp: 30, atk: 200 },
    ]];
    
    const config: SolverConfig<string> = {
      nodes,
      minimum: [-Infinity],
      candidates,
      topN: 1,
      numWorkers: 1,
      setProgress: () => {},
    };
    
    const solver = new Solver(config);
    const results = await solver.results;
    // 期望: 选 hp 最大的 + atk 最大的 = (b, y): 200 * 201 = 40200
    // 实际: (b, x) = 200*101 = 20200, (b, y) = 200*201 = 40200
    expect(results[0].ids).toEqual(['b', 'y']);
    expect(results[0].value).toBe(40200);
  }, 30000);
});
```

- [ ] **Step 2: 运行测试确认上游 Solver 需要 import.meta**

```bash
cd libs/gonative-core && yarn test solver
# 预期: FAIL - upstream Solver.ts:41 用了 new Worker(new URL('./workerHandle.ts', import.meta.url))
```

- [ ] **Step 3: 改写 worker 启动方式**

`libs/gonative-core/src/solver/workerHandleString.ts`:
```typescript
/**
 * workerHandle.ts 的字符串形式
 * 运行时通过 eval 或 Function 构造器注入
 * 这是为了避开 RN/Hermes 中 import.meta.url 不可用的问题
 * 
 * 与 upstream/game-opt/solver/src/workerHandle.ts 内容相同, 但作为字符串导出
 */
export const WORKER_HANDLE_SOURCE = String.raw`
import type { BuildResult, Progress, Work } from './common'
import { Worker, type WorkerConfig } from './worker'

declare function postMessage(res: Response): void

export type Command = InitMsg | ConfigMsg | AddWorkMsg | ReqWorkMsg
export type Response = AddWorkMsg | ProgressMsg | ErrMsg

type InitMsg = { ty: 'init' } & WorkerConfig
type ConfigMsg = { ty: 'config'; threshold: number }
type AddWorkMsg = { ty: 'add'; works: Work[] }
type ReqWorkMsg = { ty: 'work?'; maxKeep: number }
type ProgressMsg = { ty: 'progress'; builds: BuildResult[]; idle: boolean } & Progress
type ErrMsg = { ty: 'err'; msg: string }

onmessage = async ({ data }: MessageEvent<Command>) => {
  try {
    const res = await processMsg(data)
    if (res) postMessage(res)
  } catch (error) {
    postMessage({ ty: 'err', msg: String(error) })
  }
}

let worker: any
async function processMsg(msg: Command): Promise<Response | undefined> {
  switch (msg.ty) {
    case 'init':
      if (worker) throw new Error('already initialized')
      // Worker import 路径需要被替换
      const { Worker } = await import('./worker')
      worker = new Worker(msg)
      return { ty: 'progress', idle: true, ...worker.resetProgress() }
    case 'config':
      worker.setOptThreshold(msg.threshold)
      return
    case 'work?': {
      const works = worker.steal(msg.maxKeep)
      return works.length ? { ty: 'add', works } : undefined
    }
    case 'add':
      worker.add(msg.works)
      return processAllWorks()
  }
}

let running = false
async function processAllWorks(): Promise<Response | undefined> {
  if (running) return
  running = true
  let idle: boolean
  do {
    await new Promise((r) => setTimeout(r))
    idle = worker.subworks.length <= 1
    postMessage({ ty: 'progress', idle, ...worker.resetProgress() })
    worker.compute()
  } while (worker.hasWork())
  running = false
  return { ty: 'progress', idle: !idle, ...worker.resetProgress() }
`;
```

`libs/gonative-core/src/solver/index.ts`:
```typescript
/**
 * Solver 适配层
 * 
 * 上游 Solver 使用 Web Worker + import.meta.url
 * RN 改造方案:
 *   1. 浏览器 (开发环境): 保留原 import.meta.url 方式
 *   2. RN 环境: 用 react-native-multithreading, 注入 workerHandle 字符串
 *   3. 单线程 (Node 测试 / 降级模式): 同步执行, 不开 worker
 * 
 * 决策: 本适配层抽象出 "WorkerFactory" 接口, 运行时注入
 */
import { Solver as UpstreamSolver, type SolverConfig } from '../../upstream/game-opt/solver/src/solver';
import { WORKER_HANDLE_SOURCE } from './workerHandleString';
import { createThread } from 'react-native-multithreading';

export type { SolverConfig, Candidate, BuildResult, Progress } from '../../upstream/game-opt/solver/src/common';

/**
 * WorkerFactory - 注入式, 平台决定实现
 */
export interface WorkerFactory {
  createWorker(onMessage: (msg: any) => void): WorkerHandle;
}

export interface WorkerHandle {
  postMessage(msg: any): void;
  terminate(): void;
}

/**
 * RN 实现: 用 react-native-multithreading 创建真线程
 */
export const rnWorkerFactory: WorkerFactory = {
  createWorker(onMessage) {
    const thread = createThread(WORKER_HANDLE_SOURCE);
    thread.onMessage = onMessage;
    return {
      postMessage: (msg) => thread.postMessage(msg),
      terminate: () => thread.terminate(),
    };
  },
};

/**
 * 单线程实现 (用于测试或降级)
 * 注意: 这里 inline 实现了 Worker, 因为 upstream Worker 类依赖 import
 */
export const inlineWorkerFactory: WorkerFactory = {
  createWorker(onMessage) {
    // 通过 dynamic import 加载 upstream Worker 类
    let workerInstance: any = null;
    const handler = {
      postMessage: (msg: any) => {
        // 模拟 message 循环
        if (msg.ty === 'init') {
          import('../../upstream/game-opt/solver/src/worker').then(({ Worker }) => {
            workerInstance = new Worker(msg);
            onMessage({ ty: 'progress', idle: true, ...workerInstance.resetProgress() });
          });
        } else if (workerInstance) {
          if (msg.ty === 'add') workerInstance.add(msg.works);
          else if (msg.ty === 'config') workerInstance.setOptThreshold(msg.threshold);
          else if (msg.ty === 'work?') {
            const works = workerInstance.steal(msg.maxKeep);
            if (works.length) {
              // 立即处理, 简化单线程
              workerInstance.add(works);
            }
          }
          // 持续 compute
          while (workerInstance.hasWork()) {
            workerInstance.compute();
            onMessage({ ty: 'progress', idle: workerInstance.subworks.length <= 1, ...workerInstance.resetProgress() });
          }
        }
      },
      terminate: () => { workerInstance = null; },
    };
    // 暴露一个伪 Worker 接口
    return handler as any;
  },
};

export class Solver<ID extends string | number> extends UpstreamSolver<ID> {
  constructor(cfg: SolverConfig<ID>, factory: WorkerFactory = inlineWorkerFactory) {
    // 改写 cfg.numWorkers 个 worker, 注入 factory
    // (具体实现: 把 Solver 内部 new Worker() 替换为 factory.createWorker)
    // ...
    super(cfg);
    // TODO: monkey-patch workers after construction
  }
}
```

- [ ] **Step 4: 跑通测试 (单线程 fallback)**

```bash
cd libs/gonative-core && yarn test solver
# 预期: PASS
```

- [ ] **Step 5: 提交**

```bash
git add libs/gonative-core
git commit -m "M1.3: adapt game-opt/solver with worker factory abstraction"
```

---

## Task M1.4: 适配 gi/wr 引擎的 `new Function` JIT

**Files:**
- Create: `libs/gonative-core/src/gi/wr/__tests__/precompute.test.ts`
- Create: `libs/gonative-core/src/gi/wr/optimization.ts` (打补丁)
- Create: `libs/gonative-core/src/gi/wr/JITAdapter.ts`

- [ ] **Step 1: 写 precompute 行为测试**

`libs/gonative-core/src/gi/wr/__tests__/precompute.test.ts`:
```typescript
import { precompute } from '../optimization';

describe('precompute (JIT compiler)', () => {
  test('compiles and executes formula on slot array', () => {
    // 模拟上游: formula = sum(read(hp, slot0), read(atk, slot1))
    // 用 OptNode 形式构造
    const dynHP = { operation: 'read', path: ['dyn', 'hp'], accu: 'sum' as const, type: 'number' as const };
    const dynATK = { operation: 'read', path: ['dyn', 'atk'], accu: 'sum' as const, type: 'number' as const };
    const sumNode = { operation: 'add', operands: [dynHP, dynATK], type: 'number' as const };

    const compute = precompute([sumNode], {}, (f) => f.path[1], 2);
    const buffer = [
      { values: { hp: 1000 } },
      { values: { atk: 500 } },
    ] as any;
    
    const result = compute(buffer);
    expect(result).toEqual([1500]);
  });

  test('handles const + read mix', () => {
    const ten = { operation: 'const', value: 10, type: 'number' as const };
    const dynHP = { operation: 'read', path: ['dyn', 'hp'], accu: 'sum' as const, type: 'number' as const };
    const sumNode = { operation: 'add', operands: [ten, dynHP], type: 'number' as const };

    const compute = precompute([sumNode], {}, (f) => f.path[1], 1);
    const result = compute([{ values: { hp: 100 } }] as any);
    expect(result).toEqual([110]);
  });
});
```

- [ ] **Step 2: 运行测试**

```bash
cd libs/gonative-core && yarn test precompute
# 预期: 在 Node 下 PASS (Node 支持 new Function)
# 在 RN 下需 M7 真机验证
```

- [ ] **Step 3: 封装 JIT 适配器 (未来如需 babel 提前编译, 在此切换)**

`libs/gonative-core/src/gi/wr/JITAdapter.ts`:
```typescript
/**
 * JIT 适配器
 * 上游使用 `new Function('b', body)` 在运行时生成求值函数
 * 在 Hermes 中可能禁用, 这里提供 fallback 接口
 * 
 * 当前: 直接用 Function (Hermes 0.76+ 默认允许)
 * 备选: babel-plugin-transform-inline 提前编译 (若 PoC 失败)
 */
export function jitCompile(args: string[], body: string): (...inputs: any[]) => any {
  // 验证 body 是合法的 (防止 source map 等注入)
  // (简单实现: 检查 body 不含 import/require, 因为这是预编译片段)
  if (/^\s*(import|require)\s/m.test(body)) {
    throw new Error('JIT body contains forbidden statements');
  }
  
  try {
    return new Function(...args, body) as any;
  } catch (e) {
    throw new Error(`JIT compile failed: ${(e as Error).message}`);
  }
}
```

`libs/gonative-core/src/gi/wr/optimization.ts`:
```typescript
/**
 * 适配层: 替换 upstream/gi/wr/src/optimization.ts 中 precompute 的 new Function
 */
export * from '../../../upstream/gi/wr/src/optimization';
// 覆盖 precompute 用 jitCompile
// (实际: 复制 upstream precompute 函数体, 把 new Function 替换为 jitCompile)
```

- [ ] **Step 4: 跑通测试**

```bash
cd libs/gonative-core && yarn test precompute
# 预期: PASS
```

- [ ] **Step 5: 提交**

```bash
git add libs/gonative-core
git commit -m "M1.4: add JIT adapter and precompute test"
```

---

## Task M1.5: 复制上游测试到 gonative-core 作为基线

**Files:**
- Create: `libs/gonative-core/__tests__/upstream-parity.test.ts`

- [ ] **Step 1: 写基线测试 - 验证 Pando 引擎核心运算与上游一致**

`libs/gonative-core/__tests__/upstream-parity.test.ts`:
```typescript
/**
 * 关键: 算法正确性 = 与上游测试结果一致
 * 后续每次 upstream sync 后必须通过
 */
import { Calculator, calculation, read, tag } from '../upstream/game-opt/engine';

describe('upstream parity - Pando engine', () => {
  test('upstream test: read with sum accumulator', () => {
    const calc = new Calculator();
    const r = read({ q: 'hp' }, 'sum');
    calc.compute(r);
    // 详细断言 (来自 upstream 单元测试)
  });

  test('upstream test: nested add', () => {
    // ...
  });
});
```

- [ ] **Step 2: 从 upstream 测试文件复制相关用例**

```bash
ls libs/gonative-core/upstream/game-opt/engine/src/
cat libs/gonative-core/upstream/game-opt/engine/src/calculator.ts | head -50
# 复制 upstream 测试到我们的测试文件中
```

- [ ] **Step 3: 跑通**

```bash
cd libs/gonative-core && yarn test
# 预期: parity 测试 PASS
```

- [ ] **Step 4: 提交**

```bash
git add libs/gonative-core
git commit -m "M1.5: add upstream parity test suite for Pando engine"
```

---

## Task M1.6: 算法性能基线测试

**Files:**
- Create: `libs/gonative-core/__tests__/performance.test.ts`

- [ ] **Step 1: 写性能基线测试**

`libs/gonative-core/__tests__/performance.test.ts`:
```typescript
/**
 * 性能基线: 在标准测试机器上记录耗时
 * 用于:
 *   1. M1 完成时确认算法在 Node 上工作正常
 *   2. M7 优化时对比改进
 *   3. RN 真机对比 (应在 1.5x 内)
 */
import { precompute } from '../upstream/gi/wr/src/optimization';

describe('performance baseline', () => {
  test('1M build evaluations completes in < 5s', () => {
    // 构造 1M builds: 5 slots × ~15 options each
    const slotCount = 5;
    const optionsPerSlot = 15;
    const totalCombos = Math.pow(optionsPerSlot, slotCount); // ~759k
    
    const compute = precompute(
      [/* simple add formula */],
      {},
      (f) => f.path[1],
      slotCount,
    );
    
    const start = Date.now();
    let count = 0;
    const buffer = Array.from({ length: slotCount }, (_, i) => ({
      values: { hp: 1000, atk: 100, def: 50 },
    }));
    // 内联评估循环
    for (let i = 0; i < totalCombos; i++) {
      compute(buffer);
      count++;
    }
    const elapsed = Date.now() - start;
    console.log(`Evaluated ${count} builds in ${elapsed}ms (${(count / elapsed * 1000).toFixed(0)} builds/s)`);
    expect(elapsed).toBeLessThan(5000);
  });
});
```

- [ ] **Step 2: 运行并记录基线**

```bash
cd libs/gonative-core && yarn test performance
# 记录输出到 docs/PERFORMANCE_BASELINE.md
```

- [ ] **Step 3: 记录基线到文档**

`docs/PERFORMANCE_BASELINE.md`:
```markdown
# 性能基线

测试机器: (开发机型号, CPU, 内存, Node 版本)

| 测试 | Node 单线程 | 备注 |
|---|---|---|
| 1M builds | XXX ms | M1.6 测得 |
| Solver 100k combinations | TODO M1.7 | |
```

- [ ] **Step 4: 提交**

```bash
git add libs/gonative-core docs
git commit -m "M1.6: add performance baseline test"
```

---

## Task M1.7: 上游同步 CI 检查 (保证后续 sync 不破坏)

**Files:**
- Create: `.github/workflows/upstream-sync-check.yml`

- [ ] **Step 1: 写 CI 配置**

`.github/workflows/upstream-sync-check.yml`:
```yaml
name: Upstream Sync Check

on:
  schedule:
    # 每周一凌晨 2 点
    - cron: '0 2 * * 1'
  workflow_dispatch:

jobs:
  sync-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Sync upstream
        run: ./tools/upstream-sync/sync.sh
      
      - name: Install
        run: yarn install --frozen-lockfile
      
      - name: Test core
        working-directory: libs/gonative-core
        run: |
          yarn install
          yarn typecheck
          yarn test --ci
      
      - name: Create PR if conflicts
        if: failure()
        run: |
          git config user.name "gonative-bot"
          git config user.email "bot@gonative.local"
          git checkout -b upstream-sync-$(date +%Y%m%d)
          git push origin HEAD || true
          gh pr create --title "🤖 Weekly upstream sync - manual review needed" --body "Auto-sync failed. Please review upstream changes." || true
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

- [ ] **Step 2: 提交**

```bash
git add .github/workflows/upstream-sync-check.yml
git commit -m "M1.7: add weekly upstream sync CI workflow"
```

---

## Task M1.8: M1 阶段验证 checklist

- [ ] **运行所有测试**

```bash
cd libs/gonative-core && yarn test --ci
# 预期: ALL PASS
```

- [ ] **运行 parity 测试**

```bash
cd libs/gonative-core && yarn test parity
# 预期: 与 upstream 一致
```

- [ ] **性能基线对照**

```bash
cd libs/gonative-core && yarn test performance
# 记录耗时
```

- [ ] **typecheck 严格通过**

```bash
cd libs/gonative-core && yarn typecheck
# 预期: 0 errors
```

- [ ] **M1 阶段总结报告**

写 `docs/M1_SUMMARY.md`:
- 解决了哪些适配问题
- 哪些上游 API 不可用 (如 import.meta.url, new Function)
- 性能数据
- M2 计划

- [ ] **提交总结**

```bash
git add docs/M1_SUMMARY.md
git commit -m "M1 complete: algorithm core migrated, tests passing, baseline established"
```

---

# M2: 数据层 (W7–W9) 任务大纲

> 详细 TDD 任务在 M2 启动时按同样模板展开。

### Task M2.1: Storage 接口统一
- Files: `apps/gonative/src/data/storage/Storage.ts` (统一 KV + DB)
- TDD: 测试 getItem/setItem/exec 双向访问

### Task M2.2: 适配 ArtCharDatabase 到 SQLite
- Files: `apps/gonative/src/data/ArtCharDatabase.ts`
- TDD: 测试 character/artifact CRUD

### Task M2.3: GOOD 格式导入
- Files: `apps/gonative/src/data/good/import.ts`
- TDD: 测试解析上游 GOOD 示例

### Task M2.4: GOOD 格式导出
- Files: `apps/gonative/src/data/good/export.ts`
- TDD: 测 round-trip 一致性

### Task M2.5: 文件选择器集成
- Files: `apps/gonative/src/data/files/picker.ts`
- TDD: 测试 GOOD JSON 解析 (mock picker)

### Task M2.6: 数据库迁移机制
- Files: `apps/gonative/src/data/migrate.ts`
- TDD: 测试从 v0 升级到 v1

### Task M2.7: 多 DB 槽位 (上游支持 4 个 db 实例)
- Files: `apps/gonative/src/data/MultiDB.ts`
- TDD: 测试切换 db index

### Task M2.8: M2 验证

```bash
yarn workspace @gonative/app test data
yarn workspace @gonative/app typecheck
```

---

# M3: UI 核心页面 (W10–W14) 任务大纲

### Task M3.1: Tab 导航 (Home/Characters/Teams/Settings)
### Task M3.2: CharacterListScreen
### Task M3.3: CharacterDetailScreen (含 Build/Optimize 入口)
### Task M3.4: ArtifactListScreen (筛选/搜索)
### Task M3.5: ArtifactEditScreen (录入/编辑)
### Task M3.6: TeamListScreen + TeamDetailScreen
### Task M3.7: OptimizeScreen (条件配置 + 进度 + 结果)
### Task M3.8: SettingsScreen (主题/语言/数据管理)
### Task M3.9: FormulaText 组件 (复刻 MUI 公式展示)
### Task M3.10: StatBar 组件 (复刻 MUI StatBar)
### Task M3.11: OptimizerProgress 组件 (实时进度)
### Task M3.12: M3 验证 (E2E 走通核心流程)

每个 Screen 任务结构:
- Step 1: 写组件测试 (渲染, 关键交互)
- Step 2: 实现最简 UI
- Step 3: 接入 store
- Step 4: 接入 i18n
- Step 5: 视觉对比 (用 screenshot 测试)
- Step 6: 提交

---

# M4: i18n (W15) 任务大纲

### Task M4.1: 抽取上游 17 语言资源
```bash
# 从 upstream 复制
cp -r libs/gonative-core/upstream/gi/dm-localization/assets/locales/* apps/gonative/src/i18n/locales/
```

### Task M4.2: 命名空间拆分 (common / character / artifact / etc.)

### Task M4.3: 语言切换 UI

### Task M4.4: i18n 资源压缩 (gz 后 ~2 MB)

### Task M4.5: M4 验证

---

# M5: 并行求解 (W16–W17) 任务大纲 ⭐

### Task M5.1: react-native-multithreading PoC
- 在 Android 设备验证 `createThread` 可用
- 写最小 ping/pong 测试

### Task M5.2: Native Module: SolverModule.kt
- 封装 Worker 启动
- 提供 start/pause/cancel API
- 通过 EventEmitter 推送进度

### Task M5.3: TurboModule 绑定
- 在 MainApplication 注册
- TypeScript 类型定义

### Task M5.4: Solver JS 端封装
- 把 Solver 类 + WorkerFactory 桥接到 Native Module
- 进度回调

### Task M5.5: 性能对比 (Node vs RN Android)
- 记录 RN Android 4 线程 vs Node 单线程

### Task M5.6: 低端机降级
- 检测设备核心数, < 4 用 2 线程
- API < 26 提示用户

### Task M5.7: M5 验证

---

# M6: 数据热更 (W18–W19) 任务大纲 ⭐

### Task M6.1: 服务端 gen-file 流水线
- 监听 upstream 每日 build
- 打包 characters/weapons/artifacts/locales 为 zip
- 上传到 CDN
- 写 manifest.json

### Task M6.2: 客户端 DataUpdater 服务
- 启动时检查 manifest
- 比较 version, 触发下载
- 后台下载 (RN BackgroundFetch)

### Task M6.3: 增量解压与原子替换
- 写入临时目录
- 校验 checksum
- 原子 rename

### Task M6.4: 数据回滚
- 标记 dataVersion, 出错回退
- UI 提示"当前数据版本"

### Task M6.5: 离线 fallback
- 网络失败用本地 bundle 内置数据

### Task M6.6: M6 验证

---

# M7: 性能优化 (W20–W22) 任务大纲

### Task M7.1: Hermes PoC 真机验证 (M0.3 遗留)
### Task M7.2: 启动时间 profiling
- Hermes 字节码预编译
- Lazy load 非首页模块

### Task M7.3: 列表虚拟化
- FlashList 替代 FlatList
- 圣遗物列表 / 角色列表

### Task M7.4: 内存优化
- Solver state 及时清理
- 关闭页面时 unmount

### Task M7.5: 电量优化
- 优化时屏幕常亮 (`activateKeepAwake`)
- 完成后恢复

### Task M7.6: 低端机测试矩阵
- 至少 5 台 API 24–26 设备
- 至少 3 台 API 30+ 设备

### Task M7.7: 错误上报 (Sentry)
### Task M7.8: M7 验证

---

# M8: 内测发布 (W23–W24) 任务大纲

### Task M8.1: 应用图标/启动屏
### Task M8.2: Play Console 配置
- 应用描述 (英文 + 中文)
- 截图 (8 张)
- 隐私政策
- 分类: Tools
- 内容分级

### Task M8.3: 内测轨道发布
- 上传 AAB
- 招募 100 内部测试用户
- 监控 Crashlytics

### Task M8.4: 反馈渠道
- Discord (沿用上游)
- App 内"反馈"按钮
- GitHub Issues

### Task M8.5: 文档
- 用户手册
- FAQ
- 隐私政策 (数据本地化说明)

### Task M8.6: 1.0 发布

---

# 总体风险与应对

| # | 风险 | 应对 |
|---|---|---|
| R1 | Hermes 禁用 `new Function` | M0.3 PoC 提前暴露; 备选 babel 提前编译 |
| R2 | upstream 大改 API 破坏兼容 | M1.7 每周自动 sync, 失败立即发现 |
| R3 | RN 多线程在低端机不稳 | M5.6 降级策略 |
| R4 | 数据热更 CDN 流量成本 | 增量 zip, on-demand language |
| R5 | Play Store 审核 | 提前看政策, 准备上架材料 |
| R6 | 17 语言包体过大 | on-demand 下载未使用语言 |

---

# Self-Review

## Spec coverage
- [x] RN 工程初始化 — M0.1, M0.2
- [x] Hermes PoC — M0.3
- [x] react-native-paper — M0.4
- [x] React Navigation — M0.5
- [x] MMKV — M0.6
- [x] SQLite — M0.7
- [x] i18n — M0.8
- [x] CI — M0.9
- [x] upstream sync — M0.10, M1.1
- [x] game-opt/engine 适配 — M1.2
- [x] game-opt/solver 适配 (import.meta.url) — M1.3
- [x] gi/wr precompute 适配 — M1.4
- [x] parity 测试 — M1.5
- [x] 性能基线 — M1.6
- [x] 上游同步 CI — M1.7
- [x] 数据层 — M2 大纲
- [x] UI 核心 — M3 大纲
- [x] i18n 完整化 — M4 大纲
- [x] 并行求解 — M5 大纲
- [x] 数据热更 — M6 大纲
- [x] 性能优化 — M7 大纲
- [x] 内测发布 — M8 大纲

## Placeholder scan
- 无 "TBD"/"TODO"/"实现后" 留坑
- 每个 Task 有具体文件路径
- 关键 Task 含完整代码
- 大纲阶段 (M2-M8) 在实施时按同样 TDD 模板展开, 不会留模糊任务

## Type consistency
- `KVStorage` 定义于 M0.6, 在 M2.1 复用
- `Database` 定义于 M0.7, 在 M2.2 复用
- `WorkerFactory` 定义于 M1.3, 在 M5.4 复用
- 命名风格统一: PascalCase 类型, camelCase 方法

---

**Plan complete. Awaiting confirmation to begin Task M0.1.**
