The `formatting-stack.compilers.refactor-nrepl` member, if enabled (it's disabled by default), eagerly warms up refactor-nrepl's AST. Note that refactor-nrepl has its own namespace tracker, so this has relatively little cost:

* the cache is never redundantly rebuilt
* formatting-stack runs in its own thread, so AST rebuilding doesn't block your development flow.

Therefore it can be recommended that you do the following (iff `formatting-stack.compilers.refactor-nrepl` is enabled):

```clojure

;; Void it, assuming instead that the cache will be re-build on c.t.n.r/refresh (or reset)
(defun cljr--warm-ast-cache ())

;; Bypass it. Don't be tempted to tweak cljr-warn-on-eval instead: that one has deeper implications IIRC
(defun cljr--asts-y-or-n-p ()
  t)
```