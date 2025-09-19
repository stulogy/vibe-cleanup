# 🚀 VIBE Cleanup - AI-Powered Production Cleanup

**Automatically detect and fix code quality issues, mock data, duplicate code, and overengineering patterns in JavaScript/TypeScript projects.**

## ⚠️ **ULTRA-SAFE MODE - READ THIS FIRST**

🛡️ **VIBE Cleanup is designed to be ULTRA-CONSERVATIVE:**
- **NEVER deletes files automatically** - Only suggests and comments
- **REPORT-ONLY by default** - Shows issues but makes NO changes unless you explicitly request
- **REQUIRES YOUR APPROVAL** - For every single change, even adding comments
- **WHITELIST PROTECTION** - Never touches framework files, tests, or configs
- **DRY RUN FIRST** - Always shows what would change before doing anything
- **ROLLBACK INSTRUCTIONS** - Provides undo steps for any changes made

🎯 **Perfect for production codebases** - Conservative enough for enterprise use

## 🎯 Purpose

VIBE Cleanup creates an intelligent production audit script that:
- **Auto-detects** your project's module system (CommonJS vs ES modules)
- **Scans comprehensively** for mock data, duplicate code, and overengineering patterns
- **Provides actionable reports** with severity-based prioritization
- **Auto-fixes safely** by commenting out issues rather than deleting code
- **Works universally** across any JavaScript/TypeScript project setup

## 🤖 AI Agent Instructions

When a user requests production cleanup, follow this comprehensive workflow:

### Step 1: Detect Project Environment
First, check the project's `package.json` to determine the module system:
- If `"type": "module"` → Create ES module version (.mjs)
- If no type field or `"type": "commonjs"` → Create CommonJS version (.cjs)
- If mixed environment → Ask user preference

### Step 2: Generate and Execute Audit Script
Create a file named `production-cleanup-audit.mjs` (for ES modules) or `production-cleanup-audit.cjs` (for CommonJS) with the following functionality:

#### Core Features Required:
1. **File Structure Audit**
   - Detect test/debug files in root directory
   - Find result files (*.json with "result" in name)
   - Identify backup files (.backup, .old, .temp)

2. **Source Code Audit**
   - **IMPORTANT**: Exclude the audit script itself from scanning (production-cleanup-audit.*)
   - Find console statements (console.log, console.error, etc.)
   - Detect debugger statements
   - Identify TODO/FIXME comments
   - **CRITICAL**: Detect mock data patterns:
     - `mockData`, `fakeData`, `sampleData`, `dummyData`, `testData`
     - `placeholderData`, `stubData`, `mockResponse`, `fakeResponse`
     - `MOCK_`, `FAKE_`, `SAMPLE_`, `DUMMY_`, `TEST_DATA`
     - `faker.`, `@faker-js`, `generateMock`, `createMock`
     - `mockImplementation`, `mockReturnValue`, `mockResolvedValue`
   - Find hardcoded fake values (ONLY in JavaScript/TypeScript variables, NOT HTML attributes):
     - example.com/test.com emails in variable assignments
     - Fake names (John Doe, Jane Smith) in object properties or variables
     - Test passwords (password123, 123456) in string literals assigned to variables
     - Fake phone numbers (555 area code) in data objects
     - Test IDs (test-id, fake-id) in variable assignments
     - **EXCLUDE**: HTML form inputs, placeholders, type attributes, CSS values
   - Detect mock API endpoints (localhost, jsonplaceholder, mockapi, etc.)
   - Flag overly long variable names (25+ chars, AI footprint)
   - Detect overengineering patterns (CONSERVATIVE):
     - Only flag interfaces/types used exactly once with obvious names
     - Excessive nesting (>6 levels deep, not counting JSX)
     - One-liners >150 chars with 4+ chained operations
     - Skip common React/framework patterns
   - Detect duplicate code (CONSERVATIVE):
     - Only flag obvious copy-paste with identical variable names
     - Require >10 lines AND >95% similarity to avoid false positives
     - Skip common patterns (imports, exports, simple getters)
   - Detect AI-generated code patterns (CONSERVATIVE):
     - Comments >50 chars explaining 1-line functions
     - Only flag generic names in obvious contexts (const data = fetch...)
     - Optional chaining >4 levels deep (?. chains)
     - Skip legitimate use cases and common patterns

3. **Dependencies Cleanup Audit** (ENHANCED)
   - **Unused Dependencies**: Run depcheck to identify unused packages
   - **Dev Dependencies in Production**: Check for devDependencies mistakenly used in production code
   - **Outdated Packages**: Flag packages with known security vulnerabilities (optional)
   - **Duplicate Dependencies**: Find packages that serve similar purposes
   - **Heavy Dependencies**: Identify large packages used for simple tasks
   - **Missing Dependencies**: Detect imports without corresponding package.json entries
   - **Version Inconsistencies**: Find packages with conflicting version ranges

4. **UI/UX Cleanup Audit** (NEW)
   - **Unused Components**: Find React/Vue components that are never imported
   - **Duplicate Styling**: Detect similar CSS classes or styled-components
   - **Unused CSS**: Identify CSS rules not referenced in any components
   - **Inconsistent Design Tokens**: Find hardcoded colors/spacing instead of design system
   - **Accessibility Issues**: Flag missing alt text, aria labels (basic checks only)
   - **Dead Routes**: Find route definitions with no corresponding components
   - **Unused Assets**: Detect images/fonts not referenced in code
   - **Style Overrides**: Flag excessive !important usage or inline styles

5. **Configuration Review Audit** (ENHANCED)
   - **Environment Variables**: Check .env files for localhost URLs, debug flags
   - **Development Configs**: Find DEBUG=true, NODE_ENV=development in production
   - **Build Configurations**: Review webpack/vite configs for dev-only settings
   - **Database Configs**: Check for local database URLs or test credentials
   - **API Endpoints**: Find hardcoded localhost or staging URLs
   - **Feature Flags**: Identify development-only feature toggles
   - **Logging Levels**: Check for verbose logging in production configs
   - **CORS Settings**: Review overly permissive CORS configurations

6. **Code Quality Deep Analysis** (NEW)
   - **Overengineered Patterns**: Deep analysis of unnecessary abstractions
   - **AI Code Footprints**: Detect patterns typical of AI-generated code
   - **Code Complexity**: Identify functions with high cyclomatic complexity
   - **Dead Code**: Find unreachable code paths and unused functions
   - **Code Smells**: Detect long parameter lists, god objects, feature envy
   - **Inconsistent Patterns**: Find mixed coding styles within the same codebase
   - **Performance Anti-patterns**: Identify inefficient loops, unnecessary re-renders
   - **Error Handling**: Check for missing try-catch blocks or error boundaries

7. **Security Review Audit** (NEW)
   - **Hardcoded Secrets**: Find API keys, passwords, tokens in source code
   - **Sensitive Information**: Detect email addresses, phone numbers, personal data
   - **Insecure Patterns**: Flag eval(), innerHTML, dangerous regex patterns
   - **Environment Leaks**: Check for .env files accidentally committed
   - **Debug Information**: Find stack traces or internal paths exposed to client
   - **Weak Cryptography**: Identify use of deprecated crypto functions
   - **Input Validation**: Check for missing sanitization (basic patterns only)
   - **HTTPS Enforcement**: Find http:// URLs in production code

8. **Assets Audit**
   - Find development assets (test, sample, placeholder in names)

#### Severity Levels (CONSERVATIVE APPROACH):
- **CRITICAL**: 
  - Obvious mock data patterns, debugger statements, mock APIs in production code
  - Hardcoded secrets (API keys, passwords, tokens)
  - Insecure patterns (eval, innerHTML with user input)
  - Environment files accidentally committed (.env in git)
- **HIGH**: 
  - Root test/debug files, hardcoded fake values, result files that shouldn't be committed
  - Unused dependencies consuming significant bundle size
  - Development configs in production (DEBUG=true, localhost URLs)
  - Missing error handling in critical paths
  - Unused components in main application directories
- **MEDIUM**: 
  - Console statements (but allow console.error/warn), dev config flags
  - Duplicate styling patterns, inconsistent design tokens
  - Code complexity issues, overengineered patterns
  - Unused CSS rules, excessive style overrides
  - Minor security patterns (http:// URLs, weak validation)
- **LOW**: 
  - TODO comments, backup files, overly long variable names (>30 chars)
  - AI-generated code patterns, verbose comments
  - Dead routes, unused assets
  - Style inconsistencies, accessibility improvements
- **INFO**: 
  - Dependency suggestions, code style recommendations
  - Performance optimization opportunities
  - Code organization suggestions

#### Auto-Fix Capabilities (ULTRA-SAFE ONLY):
When `--fix` flag is used:
- **REPORT-ONLY MODE BY DEFAULT** - Show issues but make NO changes unless explicitly requested
- **CONSOLE.LOG CLEANUP OPTIONS** - Ask user preference, never partial replacement:
  ```javascript
  // OPTION 1 - Comment out (safer, can be restored):
  // console.log('debug info'); // VIBE_CLEANUP: Commented out console.log
  
  // OPTION 2 - Delete entirely (cleaner, permanent):
  // Line removed entirely
  
  // WRONG - Never do partial replacement that breaks code:
  // console.lo('debug info'); // This breaks the code!
  
  // ALWAYS PRESERVE these console statements:
  console.error('error'); // Keep error logging
  console.warn('warning'); // Keep warning logging
  console.info('info'); // Keep info logging (optional - ask user)
  ```
- Comment out obvious mock data (with VIBE_CLEANUP: prefix)
- **NEVER delete files or make destructive changes**
- **ALWAYS ask before any structural changes**
- **Limit fixes to 5 items per category for maximum safety**
- Create backup comments before any changes
- **ULTRA-CONSERVATIVE fixes for new audits**:
  - **Dependencies**: ONLY suggest removal (NEVER auto-remove packages)
  - **UI/UX**: ONLY add comments about unused imports (NEVER modify files)
  - **Security**: ONLY add warning comments (NEVER modify secrets)
  - **Code Quality**: ONLY add TODO comments (NEVER restructure code)
  - **Configuration**: ONLY suggest changes (NEVER modify config files)
- **MANDATORY DRY RUN** - Always show exactly what would change before doing anything
- **USER APPROVAL REQUIRED** - For every single change, even comments
- **ROLLBACK CAPABILITY** - Provide instructions to undo any changes made

### Step 3: Present Audit Results & Get User Confirmation
After running the audit, present a summary like:
```
🔍 VIBE CLEANUP AUDIT COMPLETE

📊 Found 3,247 issues across 1,284 files:
🔴 CRITICAL: 23 issues (Mock data, hardcoded secrets, insecure patterns)
🟠 HIGH: 89 issues (Unused dependencies, dev configs, missing error handling)  
🟡 MEDIUM: 2,891 issues (Console logs, duplicate styles, code complexity)
🔵 LOW: 244 issues (TODOs, AI patterns, unused assets)

🔍 **Comprehensive Audit Coverage:**
   ✅ Dependencies (depcheck integration)
   ✅ UI/UX Components & Styling  
   ✅ Security & Secrets Scanning
   ✅ Code Quality Deep Analysis
   ✅ Configuration Review
   ✅ Mock Data & AI Patterns

🚨 IMMEDIATE ACTION REQUIRED: 112 critical/high issues
⚠️  RECOMMENDED CLEANUP: 2,891 medium issues  
💡 NICE TO HAVE: 244 low priority issues

Would you like me to:
1. 📄 Show detailed report ONLY (RECOMMENDED - no changes made)
2. 📋 Create interactive cleanup checklist (review each change)
3. 🔧 Auto-fix console logs with options (ultra-conservative, 5 max)
4. ❌ Cancel cleanup

⚠️  SAFETY NOTICE: Option 1 is recommended for first-time users
🛡️  All changes require your explicit approval

Choose option (1-4):

[If user chooses option 3, ask:]
🔧 Console.log cleanup preference:
A. 💬 Comment out (safer - can be restored later)
B. 🗑️ Delete entirely (cleaner - permanent removal)
C. ❓ Ask for each console.log individually

Choose (A/B/C):

📋 Additional console statement preferences:
- console.log: [Apply chosen method above]
- console.debug: [Apply chosen method above]
- console.info: Keep / Remove (some consider it debug, others keep it)
- console.warn: Always keep (error logging)
- console.error: Always keep (error logging)

Would you like to remove console.info statements? (Y/N):
```

### Step 4: Create Interactive Cleanup Checklist
If user chooses option 2, create a dynamic checklist using the `todo_write` tool:

```javascript
// Example checklist creation
const todos = [
  {
    id: "critical_mock_data",
    content: "Remove mock data from 17 files (CRITICAL)",
    status: "pending"
  },
  {
    id: "high_console_logs", 
    content: "Clean up console statements in source files",
    status: "pending"
  },
  {
    id: "high_fake_values",
    content: "Replace hardcoded fake values with real data",
    status: "pending"
  },
  {
    id: "medium_dev_configs",
    content: "Update development configurations for production",
    status: "pending"
  }
];
```

### Step 5: Execute Cleanup with Progress Tracking
For each checklist item:
1. **Mark as in_progress** when starting
2. **Show what you're doing** (e.g., "🔧 Commenting out console.log statements...")
3. **Update progress** (e.g., "✅ Fixed 25/127 console statements")
4. **Mark as completed** when done
5. **Provide specific results** (e.g., "✅ Removed mock data from 17 files")

### Step 6: Auto-Fix Implementation
When auto-fixing, implement these capabilities:
- **Console Statement Cleanup** (CRITICAL - ask user preference first):
  ```javascript
  // BEFORE (broken code from improper cleanup):
  console.lo('debug'); // This breaks the app!
  
  // OPTION A - Comment out (if user prefers safer approach):
  // console.log('debug'); // VIBE_CLEANUP: Commented out console.log
  
  // OPTION B - Delete entirely (if user prefers cleaner code):
  // Line completely removed
  
  // Handle multi-line console statements properly:
  // OPTION A:
  // console.log(
  //   'multi-line debug',
  //   variable
  // ); // VIBE_CLEANUP: Commented out console.log
  
  // OPTION B: Entire multi-line block removed
  ```
- Comment out mock data declarations (with VIBE_CLEANUP: prefix)
- Replace fake values with placeholder text
- Update configuration files
- Remove development artifacts
- **Always ask before destructive changes**
- **NEVER use partial string replacement** - Always comment out complete statements

### Step 7: Final Summary & Cleanup
After completing cleanup tasks:
1. **Update all todos to completed**
2. **Generate final summary report**
3. **Clean up temporary script files**
4. **Provide next steps for manual review**

Example final summary:
```
🎉 VIBE CLEANUP COMPLETE!

✅ Completed Tasks:
- Removed 17 mock data files
- Commented out 2,752 console statements  
- Replaced 4 hardcoded fake values
- Updated 2 development config files

⚠️  Manual Review Required:
- 15 TODO comments need attention
- 1 backup file should be deleted
- Verify production environment variables

📄 Detailed report saved to: vibe-cleanup-report.json
🗑️  Temporary cleanup script removed

Next: Test your application thoroughly before deployment!
```

### Step 8: Script Template Structure
```javascript
// For ES modules (.mjs):
#!/usr/bin/env node
import fs from 'fs';
import path from 'path';
import { execSync } from 'child_process';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// For CommonJS (.cjs):
#!/usr/bin/env node
const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

// CRITICAL: When filtering source files, always exclude the audit script itself:
// !basename.startsWith('production-cleanup-audit')
// This prevents the script from flagging its own mock data patterns as issues

// CRITICAL: HTML/JSX Attribute Detection - NEVER flag these patterns:
// - Anything inside HTML/JSX tags: <input type="password" />
// - React/Vue props: <Component password="..." />
// - HTML attributes: name="password", type="email", placeholder="..."
// - CSS properties: { type: 'password' } in styled components
// ONLY flag JavaScript variable assignments and object properties outside of JSX

// CRITICAL: Console.log Cleanup Implementation - NEVER break code:
// OPTION A - Comment out entire lines (safer, restorable):
function commentOutConsoleLogs(content) {
  return content.replace(
    /^(\s*)(console\.log\(.*?\);?)(\s*)$/gm,
    '$1// $2 // VIBE_CLEANUP: Commented out console.log$3'
  );
}

// OPTION B - Delete entire lines (cleaner, permanent):
function deleteConsoleLogs(content) {
  return content.replace(
    /^(\s*)(console\.log\(.*?\);?)(\s*\n)/gm,
    '' // Remove the entire line including newline
  );
}

// WRONG approach - Partial replacement that breaks code:
// content.replace(/console\.log/g, '// console.log') // This breaks multi-line calls!

// ALWAYS PRESERVE console.error, console.warn - only target console.log and console.debug
// ASK USER about console.info - some want to keep it, others consider it debug logging
```

## 🎯 Key Detection Patterns

### Mock Data (CRITICAL Priority)
```javascript
// These patterns indicate AI-generated or placeholder code:
const mockData = [...];
const fakeUsers = [...];
const sampleStudents = [...];
export const MOCK_API_RESPONSE = {...};
faker.name.firstName();
mockImplementation(() => {...});
```

### Duplicate Code (CRITICAL Priority)
```javascript
// Similar functions with minor variations:
function getUserById(id) { return users.find(u => u.id === id); }
function getStudentById(id) { return students.find(s => s.id === id); }
function getTeacherById(id) { return teachers.find(t => t.id === id); }

// Repeated code blocks:
if (user && user.permissions && user.permissions.length > 0) {
  // Same logic repeated in multiple places
}
```

### Overengineering (HIGH Priority)
```javascript
// Unnecessary abstractions:
interface SingleUseInterface { id: string; } // Only used once
type OverGenericType<T, U, V> = T & U & V; // Too generic for simple use

// Excessive nesting:
if (user) {
  if (user.profile) {
    if (user.profile.settings) {
      if (user.profile.settings.theme) {
        // 4+ levels deep
      }
    }
  }
}

// Overly complex one-liners:
const result = data?.items?.filter(i => i.active)?.map(i => ({...i, processed: true}))?.sort((a,b) => a.name.localeCompare(b.name)) || [];
```

### AI-Generated Patterns (MEDIUM Priority)
```javascript
// Overly verbose comments:
// This function takes a user object and returns the user's name
function getUserName(user) { return user.name; }

// Generic variable names:
const data = fetchData();
const result = processResult(data);
const response = await apiCall();
const item = items[0];

// Excessive optional chaining:
user?.profile?.settings?.theme?.color?.primary?.hex
```

### Hardcoded Fake Values (HIGH Priority)
```javascript
// ❌ FLAG THESE - Fake data in JavaScript variables:
const user = {
  email: 'test@example.com',    // Fake email in object
  name: 'John Doe',             // Fake name in object
  password: 'password123'       // Fake password in variable
};
const phoneNumber = '555-0123'; // Fake phone in variable
const userId = 'test-id-123';   // Fake ID in variable

// ✅ NEVER FLAG THESE - Legitimate HTML form inputs:
<input type="password" />           // HTML input type
<input type="email" />              // HTML input type  
<input placeholder="Enter password" /> // HTML placeholder
<input name="password" />           // HTML name attribute
```

### Dependencies Issues (HIGH Priority)
```javascript
// Unused dependencies (detected via depcheck):
import unusedLibrary from 'unused-library'; // Never used
const { unusedFunction } = require('heavy-package'); // Only imports unused parts

// Dev dependencies in production:
import devTool from 'webpack-dev-server'; // Should only be in devDependencies
const debugTool = require('debug-tool'); // Development-only package

// Missing dependencies:
import missingPackage from 'not-in-package-json'; // Import without dependency
```

### UI/UX Issues (MEDIUM Priority)
```javascript
// Unused React components:
// Component defined but never imported anywhere
export const UnusedComponent = () => <div>Never used</div>;

// Duplicate styling:
.button-primary { background: #007bff; padding: 10px; }
.btn-main { background: #007bff; padding: 10px; } // Nearly identical

// Unused CSS:
.never-used-class { color: red; } // Class not referenced in any component

// Hardcoded design tokens:
const styles = { color: '#007bff' }; // Should use theme.colors.primary
```

### Security Issues (CRITICAL Priority)
```javascript
// Hardcoded secrets:
const API_KEY = 'sk-1234567890abcdef'; // API key in source
const PASSWORD = 'mySecretPassword123'; // Hardcoded password
const TOKEN = 'ghp_xxxxxxxxxxxxxxxxxxxx'; // GitHub token

// Insecure patterns:
eval(userInput); // Code execution vulnerability
element.innerHTML = userInput; // XSS vulnerability
new RegExp(userInput); // ReDoS vulnerability

// Environment leaks:
console.log(process.env); // Exposing all environment variables
```

### Code Quality Issues (MEDIUM Priority)
```javascript
// Overengineered patterns:
interface UserDataInterface { id: string; } // Used only once
type GenericWrapper<T, U, V, W> = T & U & V & W; // Overly generic

// High complexity:
function complexFunction(a, b, c, d, e, f, g) { // Too many parameters
  if (a) {
    if (b) {
      if (c) {
        if (d) { // Excessive nesting
          // Complex logic here
        }
      }
    }
  }
}

// Dead code:
function neverCalled() { return 'unused'; } // Function never invoked
const unreachableCode = false; if (unreachableCode) { /* never runs */ }
```

### Development Artifacts (HIGH Priority)
```javascript
// Files that shouldn't be in production:
- test-*.js in root directory
- debug-*.js files
- check-*.js files
- *-results.json files
- *.backup files
```

## 🚨 Critical Success Factors

### 🛡️ **SAFETY FIRST - NON-NEGOTIABLE RULES**
1. **NEVER delete files automatically** - Only suggest, never destroy
2. **NEVER make structural changes** - Only comment/flag issues
3. **Conservative detection** - Better to miss issues than create false positives
4. **Preserve all console.error/warn** - Only flag console.log/debug
5. **Skip framework patterns** - Don't flag normal React/Vue/Angular code
6. **Ask before any fixes** - User must confirm all changes
7. **CRITICAL: NEVER break code with partial replacements**:
   - ❌ WRONG: `console.log` → `console.lo` (breaks the app!)
   - ✅ CORRECT: `console.log('debug');` → `// console.log('debug'); // VIBE_CLEANUP`
   - Always comment out COMPLETE lines/statements, never partial text
8. **ULTRA-CONSERVATIVE approach for new audits**:
   - **Dependencies**: Only flag if depcheck confirms AND package size >1MB AND zero imports found
   - **UI/UX**: Only flag components with zero imports AND not in main app directories
   - **Security**: Only flag obvious API key patterns (sk-, pk-, ghp-) not generic passwords
   - **Code Quality**: Only flag extreme cases (>10 parameters, >10 nesting levels)
   - **Configuration**: Only flag exact matches (DEBUG=true, localhost:3000)
8. **WHITELIST PROTECTION** - Never flag these patterns:
   - Framework files (node_modules, .next, dist, build)
   - Test files (*.test.*, *.spec.*, __tests__)
   - Config files (webpack, vite, next, tailwind configs)
   - Type definitions (*.d.ts, @types packages)
   - Documentation files (README, docs, storybook)
9. **REQUIRE MULTIPLE CONFIRMATIONS** - For any auto-fix affecting >5 files
10. **DRY RUN MODE** - Always show what would be changed before making changes

### 🎯 **Quality Standards**
1. **Zero False Positives on Mock Data**: Must accurately identify actual mock/fake data vs legitimate code
2. **Safe Auto-Fixes**: Only comment out code with clear prefixes, never delete
3. **Clear Prioritization**: Critical issues must be obvious and actionable  
4. **Universal Compatibility**: Must work in any Node.js project setup
5. **Conservative Duplicate Detection**: Only flag obvious copy-paste, not similar patterns
6. **Framework Awareness**: Skip common React/Vue/Angular patterns

### 🛡️ **FALSE POSITIVE PREVENTION**
**NEVER flag these legitimate patterns:**
- **Variables named 'data', 'result', 'response'** - These are common and legitimate
- **Functions with descriptive names** - Even if they seem long
- **Test utilities and mocks** - In test directories or files
- **Configuration objects** - Even if they contain 'localhost' for development
- **Type definitions** - Interfaces and types, even if used once
- **Framework patterns** - React hooks, Vue composables, Angular services
- **Library examples** - Code that matches documentation examples
- **Internationalization** - i18n keys, translation objects
- **Environment-specific code** - Conditional logic based on NODE_ENV
- **Generated code** - Protobuf, GraphQL codegen, etc.
- **HTML Form Inputs** - `type="password"`, `type="email"`, `placeholder` attributes
- **CSS/HTML Attributes** - Any attribute values in HTML/JSX tags
- **Schema Definitions** - Database schemas, validation schemas with field types
- **Documentation Examples** - Code snippets in comments or markdown

**REQUIRE MULTIPLE INDICATORS** before flagging:
- **Mock data**: Must have 'mock', 'fake', 'sample' in name AND obvious fake values
- **Hardcoded fake values**: Must be in JavaScript variable assignments AND match fake patterns AND not be HTML attributes
- **Unused code**: Must have zero references AND not be exported
- **Secrets**: Must match specific API key patterns (sk-, pk-, ghp-) AND be in source files AND not be HTML form inputs
- **Dead code**: Must be unreachable AND not be error handling or fallback code

## 📋 Enhanced User Interaction Flow

```
User: "Run production cleanup on my project"

AI Agent:
1. 🔍 Detects project environment (ES modules/CommonJS)
2. 📝 Creates and executes appropriate audit script  
3. 📊 Presents comprehensive findings summary
4. ❓ Asks user to choose cleanup approach:
   - Auto-fix safe issues
   - Interactive checklist mode  
   - View detailed report only
5. 📋 Creates dynamic todo checklist (if chosen)
6. 🔧 Executes cleanup with real-time progress updates
7. ✅ Updates checklist as tasks complete
8. 🎉 Provides final summary and next steps
9. 🗑️ Cleans up temporary files
```

### Example Complete Session:
```
User: "Run vibe cleanup"

AI: 🔍 Detecting project environment...
    📦 Found ES modules setup
    📝 Generating cleanup script...
    🚀 Running audit...
    
    📊 AUDIT COMPLETE: Found 127 issues
    🔴 CRITICAL: 5 mock data files
    🟠 HIGH: 23 console statements  
    🟡 MEDIUM: 89 dev artifacts
    🔵 LOW: 10 TODO comments
    
    Choose cleanup approach:
    1. 🔧 Auto-fix (safe changes only)
    2. 📋 Interactive checklist  
    3. 📄 Show detailed report

User: "2"

AI: 📋 Creating cleanup checklist...
    
    ✅ TODO List Created:
    - Remove critical mock data files [pending]
    - Clean up console statements [pending]  
    - Update dev configurations [pending]
    - Review TODO comments [pending]
    
    🔧 Starting cleanup...
    
    📝 Updating: Remove critical mock data files [in_progress]
    🗑️ Commented out mock data in 5 files
    ✅ Updated: Remove critical mock data files [completed]
    
    📝 Updating: Clean up console statements [in_progress]  
    🔧 Commented out 23 console.log statements
    ✅ Updated: Clean up console statements [completed]
    
    🎉 CLEANUP COMPLETE!
    ✅ All critical and high priority issues resolved
    📄 Report saved to vibe-cleanup-report.json
    🗑️ Temporary script removed
```

## 🔧 Implementation Notes

- Always create the script as a temporary file that can be deleted after use
- Include comprehensive error handling for different project structures
- Provide clear, actionable feedback to users
- Support both interactive and automated modes
- Generate detailed reports for audit trails

## 🚀 Key Features

✅ **Universal Compatibility** - Works with any JavaScript/TypeScript project  
✅ **Smart Auto-Detection** - Automatically detects CommonJS vs ES modules  
✅ **Interactive Cleanup** - Choose your preferred cleanup approach  
✅ **Progress Tracking** - Real-time checklist updates as tasks complete  
✅ **Safe Auto-Fixes** - Comments out code instead of deleting  
✅ **Comprehensive Detection** - Finds mock data, duplicate code, overengineering patterns  
✅ **AI-Powered** - Works with any AI coding assistant  
✅ **Production Ready** - Detects critical issues that block deployment  

---

## 📖 Usage

1. **Drop this file** into your project root
2. **Ask your AI assistant**: "run vibe cleanup" 
3. **Choose cleanup mode**: Auto-fix, interactive checklist, or detailed report
4. **Review results** and address critical issues before production

Perfect for cleaning up AI-generated code, removing development artifacts, and ensuring production readiness!
