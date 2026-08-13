# META
~~~ini
description=If expression with conditional
type=expr
~~~
# SOURCE
~~~roc
if x > 5 "big" else "small"
~~~
# EXPECTED
UNCONDITIONAL CONDITION - if_expression.md:1:4:1:9
# PROBLEMS
~~~clojure
(reports
	(report
		(severity warning)
		(title "Unconditional Condition")
		(region (start 1 4) (end 1 9))
		(headline
			(reflow "This")
			(reflow " ")
			(reflow "if condition")
			(reflow " ")
			(reflow "is known at compile time, so")
			(reflow " ")
			(reflow "this conditional will always make the same choice."))
		(document
			(source-region (file "if_expression.md") (start 1 4) (end 1 9) (annotation warning) (line-text "if x > 5 \"big\" else \"small\"")))))
~~~
# TOKENS
~~~zig
KwIf,LowerIdent,OpGreaterThan,Int,StringStart,StringPart,StringEnd,KwElse,StringStart,StringPart,StringEnd,
EndOfFile,
~~~
# PARSE
~~~clojure
(e-if-then-else
	(e-binop (op ">")
		(e-ident (raw "x"))
		(e-int (raw "5")))
	(e-string
		(e-string-part (raw "big")))
	(e-string
		(e-string-part (raw "small"))))
~~~
# FORMATTED
~~~roc
NO CHANGE
~~~
# CANONICALIZE
~~~clojure
(e-if
	(if-branches
		(if-branch
			(e-dispatch-call (method "is_gt") (constraint-fn-var 218)
				(receiver
					(e-runtime-error (tag "ident_not_in_scope")))
				(args
					(e-num (value "5"))))
			(e-string
				(e-literal (string "big")))))
	(if-else
		(e-string
			(e-literal (string "small")))))
~~~
# TYPES
~~~clojure
(expr (type "Str"))
~~~
