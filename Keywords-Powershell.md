# PowerShell Keywords

This file lists PowerShell reserved keywords and special language tokens based on the PowerShell parser token kinds.

> The list is derived from PowerShell's runtime token enum: `[System.Management.Automation.Language.TokenKind]`.

## PowerShell Reserved Keywords

- Alias
- And
- AndAnd
- As
- Assembly
- Base
- Begin
- Break
- Catch
- Class
- Continue
- Data
- Define
- Do
- DynamicKeyword
- Dynamicparam
- Else
- ElseIf
- End
- Enum
- Exit
- Filter
- Finally
- For
- Foreach
- From
- Function
- Generic
- Hidden
- If
- Interface
- InlineScript
- In
- Is
- Join
- Label
- Module
- Namespace
- NewLine
- Not
- Or
- OrOr
- Parallel
- Param
- Process
- Private
- Public
- Return
- Sequence
- Static
- Switch
- Throw
- Trap
- Try
- Type
- Until
- Using
- Var
- Variable
- While
- Workflow
- Xor

## Notes

- Some items in the token list are parser-level tokens rather than typical script keywords.
- The above list focuses on reserved keyword names and excludes operator-only tokens such as `Plus`, `Minus`, `Equals`, `Comma`, etc.
- Use `Get-Help about_Keywords` in PowerShell, or consult the PowerShell documentation, for detailed keyword semantics.
