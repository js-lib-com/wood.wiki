Component source files may contain variables and resource files references, layout parameters references and expression evaluations, all using the same [at-meta](#at-meta-syntax) syntax and collectively known as at-meta annotations, for short at-meta.

Project descriptor may also contain variables references.

## at-meta Syntax

```BNF
at-meta    = AT meta
meta       = reference | parameter | evaluation
reference  = resource-type SEP ?(path SEP) name
parameter  = PARAM SEP name 
evaluation = EVAL expression
; for complete reference description see Resource Reference section
; for parameters details see Layout Parameters section
; expression is defined by Expression Evaluation section

; terminal symbols definition
AT    = "@"      ; at-meta mark
SEP   = "/"      ; path separator
PARAM = "param"  ; layout parameter reference
EVAL  = "eval"   ; expression evaluation identifier
```
