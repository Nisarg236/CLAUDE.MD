# Coding Guidelines (C++)

## Language and Tone

- Do not use buzzwords. Write in formal language that is easy to understand.
- This is a must. Zero Humor.

## Comments

- Never add comments to explain what the code does. The code states that.
- Doxygen style comments are permitted on public interfaces.
- Where a comment is genuinely necessary, keep it as short as possible and
  explain **why**, never **what**.
- Remove commented-out code. Version control keeps the history.


## Naming

Use descriptive and meaningful names. A reader should understand what a name
refers to without looking up its definition.

Do not abbreviate unless the abbreviation is standard in the domain
(`id`, `url`, `http`, `sku`). Avoid `mgr`, `svc`, `cfg`, `resp2`.


## Readability

Code should read like a description of what it does.
Keep the call site simple.

## Some additional requirements

When I request to change the design or suggest another design, make sure to cleanup everything from previous implementation that you did. There should be no dead code.

Try to search for utility functions that are already there and use them instead of creating a new one. When you are creating a new one, create in the place which has other similar utility functions and use it from there.

## Builds

- Never start a build using all available threads. Always use a reasonable
  thread count so the machine stays usable.
- State the job count explicitly rather than relying on an unbounded default.

```bash
# Avoid
make -j
make -j$(nproc)
cmake --build build --parallel

# Prefer
make -j4
cmake --build build --parallel 4
```

## Version Control

- After editing files, print a single copy-pasteable command that stages only
  the files that were edited in that session.
- List the paths explicitly and path should start from root (/), no relative paths. Never use `git add .`, `git add -A`, or `git add -u`.
- Print the command as its own shell block, with nothing else in the block.
- Never stage, commit, push anything yourself.

## Tests

- Test names should describe the behavior under test, not the method name.
- Each test should verify one behavior.

```cpp
// Avoid
TEST(ChargeTest, Charge) { ... }

// Prefer
TEST(ChargeTest, RejectsChargeWhenBalanceIsInsufficient) { ... }
```
