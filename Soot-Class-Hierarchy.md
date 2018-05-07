What follows is an exhaustive list of all the Soot `Stmt` and `Value` classes that are interpreted by Schaapi.

# `Stmt`
* `ThrowStmt`
* `DefinitionStmt`
* `IfStmt`
* `SwitchStmt`
* `InvokeStmt`
* `ReturnStmt`
* `GotoStmt`
* `ReturnVoidStmt`

# `Value`
* `Expr`
  * `InvokeExpr`
  * `UnopExpr`
  * `BinopExpr`
  * `AbstractBinopExpr`
  * `InstanceOfExpr`
  * `ShimpleExpr`
    * `PhiExpr`
  * `AnyNewExpr`
    * `NewExpr`
    * `NewArrayExpr`
    * `NewMultiArrayExpr`
  * `CastExpr`
* `Ref`
  * `IdentityRef`
  * `ConcreteRef`
    * `FieldRef`
    * `ArrayRef`
* `Immediate`
  * `Local`
  * `Constant`
* `EquivalentValue`
* ~`NewStaticLock`~
* ~`AbstractDataSource`~
