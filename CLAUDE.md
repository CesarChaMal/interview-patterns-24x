# CLAUDE.md - AI Assistant Guide for interview-patterns-24x

## Repository Overview

**interview-patterns-24x** is a comprehensive coding interview preparation resource containing **24 essential Data Structures & Algorithms (DSA) patterns** implemented in **5 programming languages** (Java, Scala, Python, TypeScript, JavaScript) with **1,200+ complete LeetCode solutions**.

### Key Statistics
- **Total Patterns**: 24 (16 core + 8 advanced)
- **Languages**: 5 (Java, Scala, Python, TypeScript, JavaScript)
- **Solutions**: 1,200+ (240 problems × 5 languages)
- **Source Files**: 200+
- **Repository Size**: ~2.7 MB (excluding node_modules and git)
- **Interview Coverage**: 100% of standard coding interview problems

### Purpose
This is a **production-ready interview preparation toolkit** providing:
- Minimal, clean implementations of 24 essential DSA patterns
- Complete coverage for all coding interview scenarios
- 1,200+ working LeetCode solutions
- Multi-language support for diverse learner preferences
- Comprehensive documentation and practice guides

---

## Directory Structure

```
/home/user/interview-patterns-24x/
├── java/                              # Java implementations
│   └── DSAPatterns.java              # Main pattern definitions (240 lines)
├── scala/                             # Scala implementations
│   └── ScalaDSAPatterns.scala        # Main pattern definitions (229 lines)
├── python/                            # Python implementations
│   └── dsa_patterns.py               # Main pattern definitions (219 lines)
├── typescript/                        # TypeScript implementations
│   └── dsaPatterns.ts                # Main pattern definitions (191 lines)
├── javascript/                        # JavaScript implementations
│   └── dsaPatterns.js                # Main pattern definitions (208 lines)
├── examples/                          # 1,200+ complete solutions
│   ├── EXAMPLES_INDEX.md             # Index of all 240 problems
│   ├── java/                         # 24 Java example files (240 solutions)
│   ├── scala/                        # 24 Scala example files (240 solutions)
│   ├── python/                       # 24 Python example files (240 solutions)
│   ├── typescript/                   # 24 TypeScript example files (240 solutions)
│   └── javascript/                   # 24 JavaScript example files (240 solutions)
├── scripts/                           # Utility scripts
│   └── validate-js.js               # JavaScript validation
├── compiled/                          # TypeScript compiled output
│   └── typescript/
├── pom.xml                           # Maven build (Java/Scala)
├── package.json                      # Node.js dependencies (TypeScript/JS)
├── package-lock.json                 # Locked dependencies
├── tsconfig.json                     # TypeScript configuration
├── requirements.txt                  # Python dependencies
├── setup-env.sh                      # Unix/Linux/macOS setup script
├── setup-env.bat                     # Windows setup script
├── count_all_languages.py            # Language statistics utility
├── README.md                         # Main documentation (31 KB)
├── PRACTICE_GUIDE.md                 # Study guide (18 KB)
└── info.txt                          # Quick setup notes
```

---

## 24 DSA Patterns

### Core Patterns (1-16) - Foundation Level
**Master these first - they cover 85% of interview problems**

1. **Sliding Window** - O(n) - Subarray/substring problems
2. **Two Pointers** - O(n) - Array traversal, palindromes
3. **Monotonic Stack** - O(n) - Next greater element
4. **Heap (Top-K)** - O(n log k) - Priority queue problems
5. **Binary Search** - O(log n) - Search in sorted arrays
6. **Backtracking** - O(2^n) - Combinations, permutations
7. **BFS** - O(V+E) - Graph traversal, shortest path
8. **Dynamic Programming** - O(n²) - Optimization problems
9. **Fast/Slow Pointers** - O(n) - Cycle detection
10. **In-place Linked List Reversal** - O(n) - Node manipulation
11. **Intervals** - O(n log n) - Merge, scheduling
12. **Prefix Sum + HashMap** - O(n) - Subarray sum problems
13. **Binary Search on Answer** - O(n log m) - Search space reduction
14. **Monotonic Deque** - O(n) - Sliding window max/min
15. **Topological Sort** - O(V+E) - Dependency resolution
16. **Union-Find** - O(α(n)) - Connected components

### Advanced Patterns (17-24) - Specialization Level
**Learn after mastering core patterns - they cover remaining 15%**

17. **Tree DFS** - O(n) - Tree traversals, path problems
18. **Trie** - O(m) - String matching, autocomplete
19. **Segment Tree** - O(log n) - Range queries and updates
20. **Fenwick Tree (BIT)** - O(log n) - Efficient prefix sums
21. **DFS + Memoization** - O(n*m) - Top-down DP
22. **Dijkstra's Algorithm** - O(E log V) - Shortest path (weighted)
23. **Bit Manipulation** - O(1) - XOR tricks, bit masking
24. **Matrix Traversal** - O(m*n) - 2D grid problems

---

## File Naming Conventions

### Language-Specific Naming Patterns

**Java**
- Main: `DSAPatterns.java` (PascalCase)
- Examples: `SlidingWindowExamples.java`, `TwoPointersExamples.java`, etc.
- Classes: PascalCase (e.g., `BinarySearchExamples`)
- Methods: camelCase (e.g., `maxSlidingWindow`)

**Scala**
- Main: `ScalaDSAPatterns.scala` (PascalCase with "Scala" prefix)
- Examples: `ScalaSlidingWindowExamples.scala`, `ScalaTwoPointersExamples.scala`, etc.
- Classes: PascalCase with "Scala" prefix
- Methods: camelCase

**Python**
- Main: `dsa_patterns.py` (snake_case)
- Examples: `sliding_window_examples.py`, `two_pointers_examples.py`, etc.
- Functions: snake_case (e.g., `max_sliding_window`)
- Classes: PascalCase (if used)

**TypeScript**
- Main: `dsaPatterns.ts` (camelCase)
- Examples: `slidingwindowExamples.ts`, `twopointersExamples.ts`, etc.
- Functions: camelCase
- Interfaces/Types: PascalCase

**JavaScript**
- Main: `dsaPatterns.js` (camelCase)
- Examples: `slidingWindowExamples.js`, `twoPointersExamples.js`, etc.
- Functions: camelCase
- Classes: PascalCase (if used)

### Pattern File Mapping

Each of the 24 patterns has corresponding example files:

| Pattern | Java | Scala | Python | TypeScript | JavaScript |
|---------|------|-------|--------|------------|------------|
| Sliding Window | `SlidingWindowExamples.java` | `ScalaSlidingWindowExamples.scala` | `sliding_window_examples.py` | `slidingwindowExamples.ts` | `slidingWindowExamples.js` |
| Two Pointers | `TwoPointersExamples.java` | `ScalaTwoPointersExamples.scala` | `two_pointers_examples.py` | `twopointersExamples.ts` | `twoPointersExamples.js` |
| ... | ... | ... | ... | ... | ... |

---

## Development Workflows

### Adding a New Pattern

When adding a new pattern (Pattern 25+), follow these steps:

1. **Update Main Pattern Files**
   - Add pattern definition to all 5 language main files
   - Include: name, time complexity, use cases
   - Location: `java/DSAPatterns.java`, `scala/ScalaDSAPatterns.scala`, etc.

2. **Create Example Files**
   - Create one file per language with 10 example problems
   - Follow naming conventions above
   - Include complete, working implementations

3. **Update Documentation**
   - Add pattern to `README.md` (patterns section)
   - Add pattern to `PRACTICE_GUIDE.md` (with 10 LeetCode problems)
   - Update `examples/EXAMPLES_INDEX.md`

4. **Update Build Configurations**
   - Add to `PATTERN_FILES` array in `java/DSAPatterns.java`
   - Verify Maven, npm, and Python builds still work

### Modifying Existing Solutions

1. **Identify the File**
   - Main implementations: `{language}/DSAPatterns.{ext}`
   - Example solutions: `examples/{language}/{pattern}_examples.{ext}`

2. **Preserve Consistency**
   - Maintain the same algorithm across all 5 languages
   - Keep time/space complexity identical
   - Use idiomatic code for each language

3. **Test Across Languages**
   - Run the solution in all affected languages
   - Verify output consistency
   - Check edge cases

4. **Update Comments**
   - Keep inline comments minimal and clear
   - Focus on "why" not "what"
   - Maintain consistency across languages

### Testing Changes

```bash
# Java
mvn compile exec:java -Dexec.mainClass="DSAPatterns"
javac examples/java/SlidingWindowExamples.java && java -cp examples/java SlidingWindowExamples

# Scala
mvn scala:run -DmainClass="DSAPatterns"
scala examples/scala/ScalaSlidingWindowExamples.scala

# Python
python python/dsa_patterns.py
python examples/python/sliding_window_examples.py

# TypeScript
npm install
npx ts-node typescript/dsaPatterns.ts
npx ts-node examples/typescript/slidingwindowExamples.ts

# JavaScript
node javascript/dsaPatterns.js
node examples/javascript/slidingWindowExamples.js
```

---

## Build and Environment Setup

### Prerequisites

- **Java**: 21+
- **Scala**: 2.13.14+
- **Python**: 3.10+
- **Node.js**: 22+ (for TypeScript/JavaScript)
- **Maven**: Latest version (for Java/Scala)

### Automated Setup

```bash
# Unix/Linux/macOS
./setup-env.sh
source ./setup-env.sh  # Persist in current shell

# Windows
setup-env.bat
```

### Manual Setup

**Java/Scala**
```bash
# Compile and run main patterns
mvn compile exec:java -Dexec.mainClass="DSAPatterns"

# Run specific examples
javac examples/java/SlidingWindowExamples.java
java -cp examples/java SlidingWindowExamples
```

**Python**
```bash
# Install dependencies
pip install -r requirements.txt

# Run main patterns
python python/dsa_patterns.py

# Run specific examples
python examples/python/sliding_window_examples.py
```

**TypeScript**
```bash
# Install dependencies
npm install

# Compile TypeScript
npm run build

# Run examples
npx ts-node typescript/dsaPatterns.ts
npx ts-node examples/typescript/slidingwindowExamples.ts
```

**JavaScript**
```bash
# Run directly (no compilation needed)
node javascript/dsaPatterns.js
node examples/javascript/slidingWindowExamples.js

# Validate
npm run lint:js
```

---

## Key Conventions

### Code Style

**Java**
- Use Java 21 features (records, pattern matching, etc.)
- Standard Java naming conventions (PascalCase classes, camelCase methods)
- Minimal imports (only what's needed)
- Clear variable names (avoid single letters except loop counters)

**Scala**
- Functional style preferred (immutable data structures)
- Use Scala collections API (`map`, `filter`, `foldLeft`, etc.)
- Pattern matching for elegant solutions
- Tail recursion where applicable

**Python**
- PEP 8 style guide
- Type hints encouraged (for clarity)
- List comprehensions for concise solutions
- Use built-in data structures (`collections`, `heapq`, etc.)

**TypeScript**
- Strict mode enabled
- Explicit type annotations
- Modern ES2020+ features
- Interface definitions for complex types

**JavaScript**
- ES6+ syntax (const/let, arrow functions, destructuring)
- Consistent with TypeScript where possible
- Clear function signatures
- Use modern array methods

### Algorithm Implementation

1. **Minimal Code**: Each solution should be concise (5-20 lines typically)
2. **Production Ready**: No bugs, handles edge cases
3. **Optimal Complexity**: Use best known time/space complexity
4. **Clear Logic**: Code should be self-documenting
5. **Consistent Across Languages**: Same algorithm, different syntax

### Example Structure

Each example file contains **10 working solutions**:
```python
# Pattern: Sliding Window Examples

# 1. Max Subarray Sum (LeetCode 643)
def max_subarray_sum(nums, k):
    # Implementation...
    pass

# 2. Length Of Longest Substring (LeetCode 3)
def length_of_longest_substring(s):
    # Implementation...
    pass

# ... (8 more problems)

# Test driver
if __name__ == "__main__":
    # Test all 10 functions
    print("1. Max Subarray Sum:", max_subarray_sum([1,2,3,4], 2))
    # ... (9 more test calls)
```

---

## AI Assistant Guidelines

### When Making Changes

1. **Always Read First**
   - Read the relevant main pattern file
   - Read existing example files for the pattern
   - Check PRACTICE_GUIDE.md for problem mappings

2. **Maintain Consistency**
   - If changing one language, update ALL languages
   - Keep the same algorithm across all implementations
   - Preserve time/space complexity

3. **Test Thoroughly**
   - Run the modified solution
   - Test edge cases
   - Verify across all affected languages

4. **Update Documentation**
   - Update README.md if changing pattern definitions
   - Update PRACTICE_GUIDE.md if changing problem mappings
   - Keep EXAMPLES_INDEX.md in sync

### Common Tasks

**Add a New Problem to an Existing Pattern**
1. Identify which pattern (1-24) the problem belongs to
2. Add the solution to the appropriate example file in each language
3. Follow the existing numbering (if pattern has 10, make it #11)
4. Update EXAMPLES_INDEX.md
5. Test in all 5 languages

**Fix a Bug in a Solution**
1. Identify the bug and its root cause
2. Fix it in the primary language (usually Python for clarity)
3. Replicate the fix across all 5 languages
4. Test with edge cases
5. Document what was fixed in commit message

**Optimize an Existing Solution**
1. Verify the optimization is valid and improves complexity
2. Implement in all 5 languages
3. Update complexity notation in comments
4. Test to ensure correctness is preserved
5. Document the optimization approach

**Add TypeScript Type Definitions**
1. Check existing TypeScript files for patterns
2. Use interfaces for complex data structures
3. Add generic types where applicable
4. Ensure strict mode compliance

### Git Workflow

**Branch Naming**
- Format: `claude/claude-md-{session-id}`
- Example: `claude/claude-md-mhy0y1f3avbaohdu-01RsRWnraxCaze4iQA4suvdx`
- Always develop on the designated feature branch

**Commit Messages**
- Format: `<type>: <description>`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Examples:
  - `feat: add pattern 25 - trie prefix matching`
  - `fix: correct binary search edge case in all languages`
  - `docs: update practice guide with new LeetCode problems`
  - `refactor: optimize sliding window implementation`

**Push Strategy**
```bash
# Always push to feature branch with -u flag
git push -u origin claude/claude-md-{session-id}

# If network errors occur, retry up to 4 times with exponential backoff
# (2s, 4s, 8s, 16s)
```

---

## Language-Specific Notes

### Java
- **Build Tool**: Maven (pom.xml)
- **Java Version**: 21+
- **Key Dependencies**: JUnit 5, jqwik (property-based testing)
- **Compilation**: `mvn compile` or `javac`
- **Execution**: `mvn exec:java` or `java -cp`
- **Testing**: JUnit 5 framework

### Scala
- **Build Tool**: Maven with Scala plugin
- **Scala Version**: 2.13.14
- **Compilation**: Maven handles via `scala-maven-plugin`
- **Execution**: `mvn scala:run` or `scala-cli`
- **Style**: Prefer functional, immutable approaches

### Python
- **Version**: 3.10+
- **Dependencies**: typing-extensions, pytest, numpy
- **Package Manager**: pip
- **Testing**: pytest with coverage
- **Type Checking**: mypy (optional but encouraged)
- **Execution**: Direct (`python file.py`)

### TypeScript
- **Version**: ES2020 target
- **Config**: tsconfig.json (strict mode enabled)
- **Compilation**: tsc (outputs to dist/)
- **Execution**: `ts-node` (development) or node (compiled)
- **Type Safety**: Full type annotations required
- **Dependencies**: Managed via npm

### JavaScript
- **Version**: ES6+ (modern Node.js)
- **No Compilation**: Direct execution with Node.js
- **Style**: Consistent with TypeScript where possible
- **Testing**: Can use Jest or direct execution
- **Validation**: `scripts/validate-js.js`

---

## Configuration Files

### pom.xml (Maven - Java/Scala)
- Java 21 toolchain configuration
- Scala 2.13.14 compiler plugin
- JUnit 5 + jqwik for testing
- Build helpers for non-standard source roots
- Execution configuration for main class

### package.json (Node.js - TypeScript/JavaScript)
```json
{
  "scripts": {
    "build": "tsc",                    // Compile TypeScript
    "start": "ts-node typescript/dsaPatterns.ts",  // Run TypeScript
    "test": "jest",                    // Run tests
    "lint:js": "node scripts/validate-js.js",  // Validate JS
    "test:js": "node javascript/dsaPatterns.js",  // Test JS
    "build:py": "python -m py_compile python/dsa_patterns.py",  // Compile Python
    "test:py": "python python/dsa_patterns.py"  // Test Python
  }
}
```

### tsconfig.json (TypeScript)
- Target: ES2020
- Strict mode: enabled
- Source maps: enabled
- Declaration files: generated
- Output directory: `./dist`

### requirements.txt (Python)
```
typing-extensions>=4.0.0
pytest>=7.0.0
pytest-cov>=4.0.0
mypy>=1.0.0
numpy>=1.20.0
```

---

## Common Operations

### Running All Examples

```bash
# Java - all 240 problems
cd examples/java && for f in *.java; do javac "$f" && java "${f%.java}"; done

# Python - all 240 problems
cd examples/python && for f in *.py; do python "$f"; done

# TypeScript - all 240 problems
cd examples/typescript && for f in *.ts; do npx ts-node "$f"; done

# JavaScript - all 240 problems
cd examples/javascript && for f in *.js; do node "$f"; done

# Scala - all 240 problems
cd examples/scala && for f in *.scala; do scala "$f"; done
```

### Running Specific Patterns

```bash
# Java - Pattern 1 (Sliding Window)
javac examples/java/SlidingWindowExamples.java
java -cp examples/java SlidingWindowExamples

# Python - Pattern 1
python examples/python/sliding_window_examples.py

# TypeScript - Pattern 1
npx ts-node examples/typescript/slidingwindowExamples.ts

# JavaScript - Pattern 1
node examples/javascript/slidingWindowExamples.js

# Scala - Pattern 1
scala examples/scala/ScalaSlidingWindowExamples.scala
```

### Counting Solutions

```bash
# Count all solutions across all languages
python count_all_languages.py

# Expected output: 1,200+ solutions
```

### Building Everything

```bash
# Build Java/Scala
mvn clean compile

# Build TypeScript
npm run build

# Compile Python (optional, for verification)
python -m py_compile python/dsa_patterns.py
python -m py_compile examples/python/*.py
```

---

## Best Practices for AI Assistants

### DO ✅

1. **Read Before Modifying**
   - Always read the file you're about to modify
   - Check related files in other languages
   - Review documentation for context

2. **Maintain Multi-Language Consistency**
   - When fixing a bug, fix it in ALL 5 languages
   - When adding a feature, add it to ALL 5 languages
   - Keep algorithms identical across languages

3. **Test Thoroughly**
   - Run the solution after making changes
   - Test edge cases (empty input, single element, large input)
   - Verify across all affected languages

4. **Follow Naming Conventions**
   - Use PascalCase for Java/Scala classes
   - Use snake_case for Python
   - Use camelCase for TypeScript/JavaScript
   - Match existing patterns exactly

5. **Preserve Code Quality**
   - Keep solutions minimal (5-20 lines)
   - Use optimal time/space complexity
   - Write self-documenting code
   - Avoid unnecessary comments

6. **Update Documentation**
   - Keep README.md, PRACTICE_GUIDE.md, and EXAMPLES_INDEX.md in sync
   - Update pattern lists when adding new patterns
   - Maintain accurate problem counts

7. **Use Git Properly**
   - Always develop on feature branches
   - Use clear, descriptive commit messages
   - Push to designated branch only
   - Follow retry logic for network errors

### DON'T ❌

1. **Don't Break Consistency**
   - Never change just one language without updating others
   - Don't use different algorithms across languages
   - Don't change naming conventions

2. **Don't Skip Testing**
   - Never commit without testing
   - Don't assume it works without running it
   - Don't ignore edge cases

3. **Don't Create Unnecessary Files**
   - Don't add files unless absolutely necessary
   - Prefer editing existing files over creating new ones
   - Don't create duplicate implementations

4. **Don't Overcomplicate**
   - Don't add unnecessary abstractions
   - Keep solutions direct and clear
   - Avoid over-engineering

5. **Don't Ignore Build Errors**
   - Fix all compilation errors immediately
   - Ensure Maven, npm, and Python builds pass
   - Address linting warnings

6. **Don't Forget Documentation**
   - Never add code without updating docs
   - Don't leave outdated information
   - Keep examples index accurate

---

## Troubleshooting

### Build Issues

**Maven Build Fails (Java/Scala)**
```bash
# Clean and rebuild
mvn clean compile

# Check Java version
java -version  # Should be 21+

# Verify pom.xml syntax
mvn validate
```

**TypeScript Build Fails**
```bash
# Clean node_modules
rm -rf node_modules package-lock.json
npm install

# Check TypeScript config
npx tsc --showConfig

# Compile with verbose output
npx tsc --verbose
```

**Python Import Errors**
```bash
# Install dependencies
pip install -r requirements.txt

# Check Python version
python --version  # Should be 3.10+

# Run from correct directory
cd /home/user/interview-patterns-24x
python examples/python/sliding_window_examples.py
```

### Execution Issues

**Java: Class Not Found**
- Ensure you're in the correct directory
- Use `-cp` flag: `java -cp examples/java SlidingWindowExamples`
- Compile before running: `javac file.java`

**Python: Module Not Found**
- Check PYTHONPATH
- Install missing dependencies: `pip install -r requirements.txt`
- Run from project root directory

**TypeScript: Cannot Find Module**
- Run `npm install` to install dependencies
- Check tsconfig.json paths
- Use `npx ts-node` instead of `ts-node`

---

## Project Status

### Completed ✅
- All 24 comprehensive DSA patterns implemented
- 1,200+ complete LeetCode solutions (240 × 5 languages)
- 5 programming languages with idiomatic code
- Optimal time/space complexities verified
- Comprehensive documentation and practice guides
- Maven, npm, and pip build configurations
- Automated environment setup scripts

### Future Enhancements 🚀
- Add comprehensive unit test suites (JUnit, pytest, Jest)
- Performance benchmarking across languages
- Interactive problem selector tool
- Additional competitive programming patterns
- Support for more languages (Go, Rust, C++, Kotlin)

---

## Quick Reference

### File Locations

| Resource | Location |
|----------|----------|
| Main Java patterns | `java/DSAPatterns.java` |
| Main Scala patterns | `scala/ScalaDSAPatterns.scala` |
| Main Python patterns | `python/dsa_patterns.py` |
| Main TypeScript patterns | `typescript/dsaPatterns.ts` |
| Main JavaScript patterns | `javascript/dsaPatterns.js` |
| Example solutions | `examples/{language}/{pattern}_examples.{ext}` |
| Practice guide | `PRACTICE_GUIDE.md` |
| Examples index | `examples/EXAMPLES_INDEX.md` |
| Build config (Java/Scala) | `pom.xml` |
| Build config (TS/JS) | `package.json` |
| Python dependencies | `requirements.txt` |

### Common Commands

```bash
# Setup environment
./setup-env.sh  # Unix/Linux/macOS
setup-env.bat   # Windows

# Build all
mvn clean compile  # Java/Scala
npm run build      # TypeScript
python -m py_compile python/dsa_patterns.py  # Python

# Run main patterns
mvn exec:java -Dexec.mainClass="DSAPatterns"  # Java
npx ts-node typescript/dsaPatterns.ts          # TypeScript
node javascript/dsaPatterns.js                 # JavaScript
python python/dsa_patterns.py                  # Python

# Test specific pattern
javac examples/java/SlidingWindowExamples.java && java -cp examples/java SlidingWindowExamples
python examples/python/sliding_window_examples.py
npx ts-node examples/typescript/slidingwindowExamples.ts
node examples/javascript/slidingWindowExamples.js
```

---

## Contact & Contribution

This is a community-driven interview preparation resource. When contributing:
- Maintain 100% test coverage
- Follow language-specific style guides
- Update all 5 language implementations
- Add comprehensive documentation
- Test across all platforms

**Note**: The current 24 patterns achieve 100% coverage for standard coding interviews. Additional patterns should target competitive programming or specialized scenarios.

---

**Last Updated**: 2025-11-13
**Repository**: interview-patterns-24x
**Branch**: claude/claude-md-mhy0y1f3avbaohdu-01RsRWnraxCaze4iQA4suvdx
