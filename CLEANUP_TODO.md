# 🧹 TODO List: Project Cleanup & Remove Duplicates

## Priority 1: Critical Duplicates & Unused Code

### ✅ Flutter App (nagla-mobile)
- [ ] **Remove unused dependencies from pubspec.yaml**
  - `dio` - Not used anywhere (using `http` package only)
  - `intl` - Not used anywhere
  - Keep: `http`, `provider`, `shared_preferences`, `google_fonts`, `cupertino_icons`

### ✅ Duplicate Mobile Projects
- [ ] **Remove naglaMobile folder** (React Native)
  - This is an old/unused React Native project
  - Keep only `nagla-mobile` (Flutter)
  - Location: `/naglaMobile/` (entire folder)

### ✅ Web App (nagla-web)
- [ ] **Remove unused React/TypeScript files**
  - Remove `/nagla-web/src/` folder entirely
    - `App.tsx` - Not used (app uses HTML files)
    - `main.tsx` - Not used
    - `App.css` - Not used
    - `index.css` - Not used
    - `components/RegisterForm.tsx` - Not used
    - `components/RegisterForm.css` - Not used
  - App uses `index.html`, `admin.html`, etc. directly

- [ ] **Remove unused React dependencies from package.json**
  - `react`
  - `react-dom`
  - `@types/react`
  - `@types/react-dom`
  - `@vitejs/plugin-react`
  - `@nagla/design-system`

- [ ] **Remove unused Vite/TypeScript config** (if not building)
  - `vite.config.ts` - Only needed if using Vite build
  - `tsconfig.json` - Only needed for TypeScript
  - `tsconfig.node.json` - Only needed for TypeScript
  - **Note**: Check if these are used for build process first

### ✅ Root Level Files
- [ ] **Remove unused root files**
  - `app.module.ts` - Old/unused
  - `main.ts` - Old/unused
  - `design-system/` folder - Unused design system
  - `infra/` folder - If not using Terraform infrastructure
  - `users/user.entity.ts` - Duplicate (exists in nagla-backend/src/users/)
  - Root `node_modules/` and `package.json` - If not using root-level packages

## Priority 2: Code Consolidation

### ✅ API Constants Duplication
- [ ] **Consolidate duplicate API_BASE definitions**
  - Found in: `admin.js`, `script.js`, possibly in HTML files
  - Solution: Keep in one place (admin.js) and import/reference from there
  - Or create shared `config.js` file

- [ ] **Consolidate duplicate getAuthHeaders function**
  - Found in: Multiple files
  - Solution: Move to shared utility file

- [ ] **Consolidate duplicate checkAdminAccess function**
  - Found in: Multiple files
  - Solution: Move to shared utility file

### ✅ Function Duplication
- [ ] **Check for duplicate loadDashboard()**
  - Review `admin.js` for duplicate implementations
  - Consolidate into single function

- [ ] **Check for duplicate loadPoolsData()**
  - Review `admin.js` for duplicate implementations
  - Consolidate into single function

## Priority 3: Documentation Cleanup

### ✅ Flutter App Documentation
- [ ] **Consolidate nagla-mobile documentation files**
  - Current: 6 MD files (README.md, GET_STARTED.md, QUICK_START.md, SETUP.md, CHECKLIST.md, PROJECT_SUMMARY.md)
  - Keep: `README.md` (main), `QUICK_START.md` (quick reference)
  - Remove or merge: GET_STARTED.md, SETUP.md, CHECKLIST.md, PROJECT_SUMMARY.md
  - Or consolidate into one comprehensive README.md

### ✅ Assets Cleanup
- [ ] **Remove empty assets/images directory**
  - `/nagla-mobile/assets/images/` - Only contains `.gitkeep`
  - Either add actual images or remove if not needed

### ✅ Build Artifacts
- [ ] **Remove generated files** (can be regenerated)
  - `/nagla-web/dist/` - Build output (add to .gitignore if not already)
  - `/nagla-backend/dist/` - TypeScript build output (add to .gitignore if not already)

## Priority 4: Verification

### ✅ After Cleanup - Verify
- [ ] Test Flutter app still works after dependency removal
- [ ] Test Web app still works after removing React files
- [ ] Test Backend still works
- [ ] Verify no broken imports/references
- [ ] Run build commands to ensure everything compiles

## Summary

### Files/Folders to Remove:
1. `/naglaMobile/` - Entire React Native project
2. `/nagla-web/src/` - Entire React/TypeScript folder
3. `/design-system/` - Unused design system
4. `/infra/` - If not using Terraform
5. Root `app.module.ts`, `main.ts`
6. Root `users/user.entity.ts`

### Dependencies to Remove:
1. `dio`, `intl` from nagla-mobile/pubspec.yaml
2. All React dependencies from nagla-web/package.json

### Code to Consolidate:
1. API_BASE definitions
2. getAuthHeaders function
3. checkAdminAccess function
4. loadDashboard/loadPoolsData if duplicated

### Documentation to Consolidate:
1. Reduce nagla-mobile docs from 6 files to 2-3 files

