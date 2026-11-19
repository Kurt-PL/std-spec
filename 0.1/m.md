# M. Mathematical model

This annex is normative, except the subclauses that it marks informative. It states as formulas the definitions and the constraints of §2.3 and §5.12, and definitions and constraints of §8.1.

## M.1 Conventions

M.1.1 A formula of this annex states a definition or a constraint that the body clause named in the heading of its subclause states. A symbol of a formula is a term that a clause of the body or an item of this annex defines, or a variable. A variable stands for a thing of the kind that the formula says it is, as *o* for an object and *r* for a reference. The terms that M.1.5, M.2.6, and M.4.5 define are terms of the informative subclauses of this annex only.

M.1.2 The symbols ∧, ∨, ¬, ⇒, and ⇔ stand for conjunction, disjunction, negation, implication, and equivalence. The symbol ¬ binds more tightly than ∧, ∧ more tightly than ∨, ∨ more tightly than ⇒, and ⇒ more tightly than ⇔. The symbols ∈, ∪, and ⊆ stand for membership, union, and inclusion of sets, and {…} forms a set. The symbols = and ≠ stand for identity and its negation, ≥ for the order of numbers, and min(*k*, *l*) for the lesser of two numbers. The symbol *ι*<sub>*a*</sub> is the one §2.2.1 defines.

M.1.3 A formula of the form “for each *X*: *P*” states *P* of every *X*, and “for some *X*: *P*” states *P* of at least one *X*. The statement *P* runs to the end of the item. A semicolon separates parts of one item, each of which is stated.

M.1.4 An item is a numbered paragraph. The items of a subclause follow the order of the sentences of the body subclause that its heading names. An item that refers to a formula that a body clause carries restates nothing.

M.1.5 A theorem of this annex is a statement about its definitions. Where one does not hold, this specification is defective. A **proof sketch** is the outline of an argument that such a theorem holds. A proof sketch states nothing that its theorem does not state. Both stand only in a subclause that is marked informative.

## M.2 The ordering of τ

This subclause states as formulas the definitions and the constraints of §2.3. A symbol that an item of this subclause first writes is the one that the item defines. A fence in this subclause is an execution ordering fence. In it, *x*, *y*, *z*, and *j* are evaluations, *J* is a joint access, *p*, *q*, and *l* are parts, *s* is a point of an evaluation, *w* is a write, *a* is a cell, *e* is an execution context, *T* is a point of the order of happening, *k* and *m* are kinds, and *o* is an outcome, success or failure. *p* ∈ *x* states that *p* is a part of *x*, *p* <<sub>h</sub> *q* that *p* happens before *q*, and *x* <<sub>po</sub> *y* that *x* is earlier than *y* in the programme order of one context.

### M.2.1 Parts and happening (§2.3)

M.2.1.1 A joint access *J* is one evaluation; its parts are a load part and, where it stores, a store part. An atomic access outside a joint access is one evaluation, and any other access is one evaluation for each read or write it performs, or one evaluation where it performs none. An evaluation that is no joint access has one part.

M.2.1.2 kinds(*J*) = kinds(*p*) = {load, store} for *p* ∈ *J*. For *x* of no joint access and *p* ∈ *x*, kinds(*x*) = kinds(*p*) has load where *x* reads, and store where *x* writes.

M.2.1.3 <<sub>h</sub> is a strict total order on the parts of the execution. Every part of every evaluation of the execution is one of them. The load part of *J* <<sub>h</sub> the store part of *J*.

M.2.1.4 early(*p*) ⇔ for some *x*, *y*, and *q* with *p* ∈ *x* and *q* ∈ *y*: *y* <<sub>po</sub> *x* ∧ *p* <<sub>h</sub> *q*.

M.2.1.5 An atomic store, and the store part of *J*, makes one write of all its cells (§2.2.4). For each part *p* that reads and each cell *a* it reads: obs(*p*, *a*) = *ι*<sub>*a*</sub>, or obs(*p*, *a*) is a write of *a* made by a part *q* with *q* <<sub>h</sub> *p*; and *p* yields at *a* the symbol that obs(*p*, *a*) places there. obs(*x*, *a*) = obs(*p*, *a*) for the part *p* ∈ *x* that reads.

### M.2.2 Early parts (§2.3.1)

M.2.2.1 *x* tied *y* ⇔ *x* <<sub>po</sub> *y* ∧ (*x* and *y* access a common cell, or *x* and *y* are fences with an ordering property in common, or for some (*k*, *m*): (*y* a fence with (*k*, *m*) and *k* ∈ kinds(*x*)) or (*x* a fence with (*k*, *m*) and *m* ∈ kinds(*y*)), or *x* or *y* is a `guard()`).

M.2.2.2 alike(*p*, *q*) ⇔ (*p* is of a σ operation ⇔ *q* is) ∧ ((*p* and *q* are of fences with the same ordering properties) ∨ (*p* and *q* are of accesses and their kinds, cells, and operand values are the same) ∨ (*p* and *q* are of evaluations that access nothing and are no fence, and their operations and operand values are the same)). The operands of the parts of a joint access are those that §2.3.4 gives.

M.2.2.3 A **run** *g* of *e* is a finite sequence, possibly empty, of evaluations that *e* performs from its entry state, each with what it yields and receives and whether it succeeds; *g*·*x* is *g* followed by *x*, and ⟨⟩ the empty run. In *g*·*x* at *T*, with *q* the first part of *x*: *x* takes the first in <<sub>h</sub>, if any, of the parts *p* of *e* that have happened, with alike(*p*, *q*), that no evaluation of *g* takes. Where that is the load part of *J*, *x* also takes the store part of *J*, if that part has happened. The evaluations of the execution take its parts likewise.

M.2.2.4 In *g*·*x*, *x* yields, or receives, what a part that it takes has yielded, or received. Every other read yields, at each cell it reads, any symbol that M.2.2.9 and M.2.2.10 permit, and every other σ operation receives any member of *Σ*. An open joint access (M.2.5.3) does any *o* ∈ permitted(*J*, *v*) (M.2.5.1), *v* the value its load part yields.

M.2.2.5 For *Q*(*g*, *x*): cert(*g*, *Q*) ⇔ (for some *x*: *g*·*x* is a run) ∧ (for each *x*: *g*·*x* is a run ⇒ *Q*(*g*, *x*) ∨ cert(*g*·*x*, *Q*)), cert being the least relation for which this holds.

M.2.2.6 done<sub>*g*</sub>(*z*) ⇔ *z* takes a part ∧ (*z* is a joint access that succeeds ⇒ *z* takes a store part). ready<sub>*p*</sub>(*g*, *x*) ⇔ *x* takes *p* ∧ (for each *z* in *g*: *z* tied *x* ⇒ done<sub>*g*</sub>(*z*)) ∧ (*p* is the store part of a joint access that fails ⇒ the operation that performs the joint access *x* has the operand values of the one that performs that of *p*).

M.2.2.7 early(*p*) ⇒ cert(⟨⟩, ready<sub>*p*</sub>), in the runs at the point before *p* happens, in which an evaluation *x* can take *p* too, last in <<sub>h</sub>, and, where *p* is a store part, only if alike(*p*, *r*) for the store part *r* of *x*.

M.2.2.8 For a load part *l*: early(*l*) ⇒ cert(⟨⟩, ready<sub>*l*</sub> ∧ *F*) ∨ cert(⟨⟩, ready<sub>*l*</sub> ∧ ¬*F*), in the runs of M.2.2.7, *F*(*g*, *x*) stating that an outcome assumption of failure holds about *x*.

M.2.2.9 An early *p* can make a load assumption about points of evaluations *j* of its context that read, where some run *g*·*j* at the point before *p* happens has *j* taking no part that has happened, or some *z* in *g* with ¬done<sub>*g*</sub>(*z*). A point of an evaluation is a pair of its programme point and the number of times its context has occupied it. The assumption holds in the runs of M.2.2.7 and M.2.5.4 for *p*, and at every point from the one at which *p* happens.

M.2.2.10 Let a load assumption be made about the point of *j*, *g*·*j* a run in which *j* takes no part that has observed, and *y* the last evaluation of *g* with *y* tied *j*. For each cell *a* that *j* reads and *y* accesses, *j* yields the symbol that *y* places at *a*, or, where *y* places none there, that *y* yields there.

M.2.2.11 For an evaluation *j* of the execution that reads, about whose point a load assumption is made: obs(*j*, *a*) is the write that *y* makes at *a*, or, where *y* makes none, obs(*y*, *a*), for *y* the last evaluation of the execution before *j* in <<sub>po</sub> with *y* tied *j*, and each cell *a* that both access.

### M.2.3 Fences (§2.3.2)

M.2.3.1 A `guard()` is one evaluation that has all four ordering properties, and any other fence is one evaluation for each ordering property it has, those standing in <<sub>po</sub> in the order (load, load), (store, store), (load, store), (store, load). For *x* a `guard()`, or *x* an evaluation that accesses nothing and is no fence: *q* <<sub>h</sub> *p* for every *z* <<sub>po</sub> *x*, every *q* ∈ *z*, and every *p* ∈ *x*.

M.2.3.2 A write of M.2.3 is a write that an evaluation makes. For each context *e* the sets *H* (the writes conveyed to *e*), *B* (its antecedents), *L* (its load antecedents), and *R* (its store antecedents), and for the programme the set *P* (published), begin empty. *M* is the set of writes *e* has made, and *O* the set of writes other contexts have made.

M.2.3.3 A part of *e* that observes a write *w*: *H* gains *w* and conv(*w*). A part of *e* that makes a write *w*: *H* gains *w*, and conv(*w*) = {*w*} ∪ *R* ∪ *Q*. Where the part is the store part of a joint access that fails, with load part *l*, *Q* is the union of conv(obs(*l*, *a*)) over the cells *a* that *l* reads at which obs(*l*, *a*) is no initial write; otherwise *Q* is empty.

M.2.3.4 A fence of *e* with one ordering property:

- (load, load): *L* gains *H* ∩ (*P* ∪ *O*).
- (store, store): *R* gains *M*.
- (load, store): *R* gains *H* ∩ *O*.
- (store, load): *P* gains *M*; then *B* gains *P*.

M.2.3.5 A `guard()` of *e*: *H* gains *P*; then *P*, *B*, and *R* each gain *H*.

M.2.3.6 For *x* of no joint access that reads, and for a joint access *x* at its load part, la(*x*) = *L* ∪ *B*. pre(*x*) is la(*x*) where *x* is of no joint access and reads; *R* ∪ *B* at *x* where *x* is of no joint access and writes; and, where *x* is a joint access, la(*x*) together with, where it stores, *R* at its store part. ant(*x*) is *B* at the first part of *x*.

### M.2.4 Cell order and common order (§2.3.3)

M.2.4.1 For each cell *a*, <<sub>*a*</sub> is a strict total order on *ι*<sub>*a*</sub> and the evaluations that access *a*. ≺ is a strict total order on the evaluations that access a cell. In both, a write that an evaluation makes stands where that evaluation stands.

M.2.4.2 *x* accessing *a* ⇒ *ι*<sub>*a*</sub> <<sub>*a*</sub> *x*.

M.2.4.3 *x* <<sub>po</sub> *y*, both accessing *a* ⇒ *x* <<sub>*a*</sub> *y*.

M.2.4.4 *x* reading *a* ⇒ obs(*x*, *a*) is the last in <<sub>*a*</sub> of the writes of *a* before *x*.

M.2.4.5 *w* ∈ pre(*x*), *w* a write of *a*, *x* accessing *a* ⇒ *w* <<sub>*a*</sub> *x*.

M.2.4.6 *x* <<sub>*a*</sub> *y*, *y* writing *a* ⇒ *x* ≺ *y*.

M.2.4.7 *w* ∈ ant(*x*), *x* accessing a cell ⇒ *w* ≺ *x*. *x* observes *w*, and *w* is made by another context or is in la(*x*) ⇒ *w* ≺ *x*.

M.2.4.8 For each write *w* to *a*, made by the part *q*: the parts *p* that read *a*, with *q* <<sub>h</sub> *p*, that no σ operation performs, and with obs(*p*, *a*) <<sub>*a*</sub> *w*, are finitely many.

### M.2.5 Joint accesses (§2.3.4)

M.2.5.1 permitted(*J*, *v*) is {success} where the rule of *J* states no condition, {failure} where it states a condition φ and ¬φ(*v*), and {success, failure} where φ(*v*).

M.2.5.2 *J* succeeds ⇒ *J* has a store part, which stores what the rule of *J* states. *J* fails and has a store part ⇒ the rule permits it, and the part places at each cell the symbol that the load part observed there. *J* in the execution does a member of permitted(*J*, *v*), *v* the value its load part yields there. In a run, *J* that fails has a store part wherever its rule permits one.

M.2.5.3 In a run, *J* that takes a store part that has happened does as the joint access of that part did, *J* about which an outcome assumption holds does as assumed, and any other *J* is **open**.

M.2.5.4 An early *p* can make an outcome assumption *o* about the joint access *J* that takes a load part *l* that has happened, the assumption staying with *l*, or about the *J* at a point *s* about which a load assumption is made, the assumption staying with *s* before its load has happened and after. *p* can make it only where, for some symbols *u*: cert(⟨⟩, *Q*), in the runs at the point before *p* happens, with the load assumptions of *p* and without its outcome assumptions, *Q*(*g*, *x*) stating that *x* is *J*, that its load part yields *u*, that *o* ∈ permitted(*x*, *v*), *v* the value that *u* represents, and, where a load assumption is made about *J*, that *x* takes no part that has happened. The assumption holds in the runs of M.2.2.7 for *p* and in every run at each point from the one at which *p* happens. There *o* ∈ permitted(*J*, *v*), *v* the value the load part of *J* yields, and every outcome assumption about *J* is *o*. In the execution, *J* does *o*.

### M.2.6 Properties of admissible executions (informative)

M.2.6.1 The theorems of this subclause concern plain programmes and, of their complete executions (M.2.6.2), those that comprise finitely many evaluations. A programme is **plain** where each evaluation of it is of an atomic load, of an atomic store, of a compare-and-swap (§8.6), or of an execution ordering fence, or performs no operation; where none is a σ operation; where no execution context is entered by an external invoker; where each access names at least one cell; and where what each evaluation performs, with the values it names, is determined by the values that the accesses before it in the programme order of its execution context yielded. In this subclause a value lies in a set of symbols where each symbol that represents it lies in the set.

M.2.6.2 An execution is **complete** where it comprises every evaluation of each of its execution contexts. The **summary** of a complete execution comprises, for each access of each execution context, the value that it yielded, for each joint access, whether it succeeded, and, for each cell, the symbol that the last write to the cell in the cell order places.

M.2.6.3 A **sequential performance** of a plain programme performs evaluations of its execution contexts, from the first of each, one after another, those of each execution context in its programme order, each evaluation as a whole, a joint access with both its parts in one step; in it a read yields at each cell it reads the symbol that the last write to that cell before it places, or the symbol of the initial write of the cell where there is none; and a joint access succeeds only where the value its load part observes satisfies the condition its rule states, and performs no store where it fails. An **interleaving** is a sequential performance that comprises every evaluation of each execution context, and a **partial interleaving** is one that comprises finitely many evaluations of each.

M.2.6.4 Values &mdash; Let *S* be a set of symbols that contains the initial symbol of each cell and that the operations of a plain programme do not leave: where the symbols that an evaluation reads, and the values that the accesses before it in the programme order of its execution context yielded, lie in *S*, the symbols that it places and the value that it yields lie in *S*. Then, in each execution of the programme that M.2.6.1 describes, each symbol that a write places and each value that an evaluation yields lies in *S*.

M.2.6.5 In a sequential performance, two accesses of different execution contexts, the first performed before the second, **conflict** where they name a cell in common and one of them writes. They are **ordered by guards** where a `guard()` of the execution context of the first is performed after the first, and a `guard()` of the execution context of the second is performed after that `guard()` and before the second. A joint access counts here as one access, which reads and, where it stores, writes. A **race** of a sequential performance is a pair of accesses that conflict, that are not both accesses that stand immediately between two evaluations of `guard()` in the programme order of their execution contexts, and that are not ordered by guards. A plain programme is **race-free** where no interleaving and no partial interleaving of it has a race. Accesses are ordered here by `guard()` alone, and an execution ordering fence that names fence words orders none: a programme whose conflicting accesses are kept apart by such fences, as by a lock taken with `guard.rl.ws()` and released after `guard.rs.ws()`, is not race-free in this sense.

M.2.6.6 Race-free programmes &mdash; Each complete admissible execution of a race-free plain programme has the summary of an interleaving of the programme.

M.2.6.7 Write-back &mdash; Let a plain programme be race-free. For each complete admissible execution of the programme, there is a complete admissible execution of the programme in which no joint access that fails has a store part, with the same summary.

M.2.6.8 Proof sketch of M.2.6.4 &mdash; Proceed by induction along <<sub>h</sub>. A part that is not early places what the programme computes from values that the execution has yielded, and those lie in *S*. For an early part *p*, M.2.2.7 states cert(⟨⟩, ready<sub>*p*</sub>). Choose, evaluation by evaluation, a run that yields symbols of *S* wherever M.2.2.4 and M.2.2.10 leave them free; by induction on cert, it comes to an evaluation ready for *p*. By induction along the run, each value yielded in it lies in *S*, an evaluation about whose point a load assumption is made taking, at each cell that the evaluation of M.2.2.10 accesses, a symbol that it places or yields, and at every other cell a symbol of *S*. So the part alike *p* places symbols of *S*, and *p* places the same. The store part of a joint access that fails places what its load part observed.

M.2.6.9 Proof sketch of M.2.6.6 &mdash; In the execution, two accesses are ordered by guards as M.2.6.5 has it, with happening in place of performing. Proceed by induction on a point *T* of the order of happening, to show that two accesses of different execution contexts that conflict, and do not both stand immediately between two evaluations of `guard()`, are ordered by guards wherever the parts by which they conflict have both happened before *T*.

&mdash; The **replayed** accesses at *T* are those of each execution context before which, in its programme order, every evaluation has happened by *T* (M.2.1.3), and whose own first part has happened before *T*. They are performed again as a partial interleaving (M.2.6.3), in an order that keeps programme order, the order by guards, and the cell orders, and need not keep the order of happening. These three have no cycle together. A step of programme order with no `guard()` in it leaves an access that does not stand immediately between two evaluations of `guard()`, so, by the induction, every conflict that leads into that access is ordered by guards, and the order by guards runs on through the step. What is left of a cycle are steps of the order by guards and conflicts of two accesses that both stand between guards; those agree with the common order, which has no cycle with the order by guards, since `guard()` publishes writes and makes them antecedents (M.2.4.6, M.2.4.7). A joint access stands in the replay as one access, at its place in the cell order (M.2.4.1).

&mdash; Values are compared as symbols, and writes are not. An evaluation that observed a write of a failed joint access reads in the replay the symbol that the load part of that joint access observed (M.2.5.2), and each replayed evaluation that reads yields what it yielded in the execution.

&mdash; Let a part that happens at *T*, of an access *a*, break the claim with an access *b*. Where *a* can itself be performed again, each evaluation before it having happened, and *b* stands immediately between two evaluations of `guard()`, both are put into the replay, which is then completed: it has a race, and no execution context is run ahead.

&mdash; Otherwise, the execution context of each of *a* and *b* that is not in the replay, of one of them or of both, is run forward from the replay, one after the other, passing no `guard()`. What it performs agrees, place by place in programme order, with what that context has done early, since the context is certain to come to an evaluation that takes an early part (M.2.2.7), and this run is one way it goes; or else a first evaluation that reads yields another symbol, and then there is a write to its cell that no guards order with it, which is a race.

&mdash; In every run the evaluations before one ready for an early part, and tied to it, are done (M.2.2.6, M.2.2.7), so a run takes the part at the same evaluation (M.2.2.3). What an evaluation about whose point a load assumption is made yields in a run is the symbol that M.2.2.10 gives it. The values of the run permit what the outcome assumptions assume, and the run does as assumed (M.2.5.4).

&mdash; When the runs have reached the two accesses, no `guard()` orders them: a race. The programme is race-free, so the claim holds at *T*.

&mdash; At the last point every two such accesses are ordered by guards, so the cell orders and programme order have no cycle together (M.2.4). A linear extension of them is an interleaving, and its summary is that of the execution.

&mdash; Where the programme sets no common bound on the evaluations of its execution contexts, the execution ends within some number of evaluations of each. Each certainty that M.2.2.7, M.2.2.8, and M.2.5.4 state is reached within some number of evaluations in every run, whatever loops do beyond: this follows by induction on cert (M.2.2.5), since a plain programme has no σ operation and an evaluation that reads has finitely many symbols to yield, *Γ* being finite (§1.2). The programme is cut after the greater of the two numbers, with a `guard()` appended at the cut wherever the values yielded differ from those of the execution, so that the cut makes no race. The interleaving found for the cut programme is one of the programme. Race-freedom is asked of partial interleavings too (M.2.6.5), since a programme can have schedules that never complete.

M.2.6.10 Proof sketch of M.2.6.7 &mdash; Every interleaving of a plain programme is an admissible execution in which no joint access that fails has a store part. Perform its evaluations one after another, each with all its parts: no part is early and no assumption is made. Take the order of performance for every cell order and for the common order. Every write that an evaluation observes, every one in its pre, every one that it conveys besides its own, and every antecedent that it stands after were made before that evaluation, and the last write to a cell before an evaluation that reads it is the one that evaluation observes; so the items of M.2.4 hold. By M.2.6.6 the given execution has the summary of an interleaving, and the statement follows.

## M.3 Type inference

This subclause states as formulas the definitions and the constraints of §5.12.

The symbols *e*, *e*′ stand for constructs, *d* for a declaration, *p* for a pattern, *b*, *b*′ for bindings, *s*, *c*, *t*, *u*, *v* for types, *a* for a type or a dependence argument, *h* for an omitted argument, *X*, *Y* for sets of expressions, *K* for a set of types, *P* for a set of pairs of types, *F* for a set of pairs of an omitted argument and an argument, and *U* for a unit (M.3.5.3). A construct that §5.12 requires not to appear is rejected.

### M.3.1 Declarations and bindings (§5.12)

M.3.1.1 An inferred type in the type annotation of a `let`, `const`, or `static` declaration, or of an implanted constant that appears directly in an `impl` block ⇒ the declaration is equivalent to the same declaration with the annotation omitted; an inferred type that is an argument of an instantiation or of a generic argument list is an omitted argument; any other inferred type that gives the type of an expression *e* within which it lies is the type that M.3.3 determines for *e*.

M.3.1.2 *d* has an initializer or an expression *e* and no type annotation ⇒ the type of *d* is the type that M.3.3 determines for *e*.

M.3.1.3 *d* is a `let` declaration with no initializer ⇒ the matched type of its pattern is the type annotation of *d* where *d* has one; otherwise it is, for a composite pattern, the type that its path denotes, or the variant type that declares the variant that its path denotes; for an anonymous struct pattern, the anonymous struct type whose element types are the matched types of its element patterns; and for an identifier pattern, the type of its binding.

M.3.1.4 In M.3.1.4 to M.3.1.7, *b* and *b*′ stand for bindings of `let` declarations that have neither an initializer nor a type annotation. *b* draws on *b*′ ⇔ the pair (*b*, *b*′) lies in the least transitive relation that contains each pair (*b*, *b*′) for which no enclosing pattern gives *b* a type, no enclosing pattern gives *b*′ a type, and, for some simple assignment, an identifier expression that names *b* is its leading operand and an identifier expression that names *b*′ occurs in its following operand.

M.3.1.5 *b*′ is in the group of *b* ⇔ *b*′ = *b*, or *b* draws on *b*′ ∧ *b*′ draws on *b*.

M.3.1.6 *b* is a binding to which no enclosing pattern gives a type ⇒ *X*<sub>*b*</sub> is the set of the expressions *e* such that *e* is the following operand of a simple assignment whose leading operand is an identifier expression that names a binding of the group of *b*, and no identifier expression that names a binding of the group of *b* occurs in *e*.

M.3.1.7 *b* as in M.3.1.6: *X*<sub>*b*</sub> is not empty ⇒ the type of *b* is the common type of *X*<sub>*b*</sub> (M.3.4); *X*<sub>*b*</sub> is empty ⇒ synthesis of the type of *b* is undetermined and its default type is `void`. For M.3.2 to M.3.5 the type of *b* is the type of a construct that is the initializer of the declaration of *b*.

M.3.1.8 The types of the bindings and of the names that `const` declarations introduce are determined with a set *B* of such names that have a type, each with its type. *B* contains at the start each such name whose declaration has a type annotation other than `?`, with that annotation. Propagation adds to *B* a name *b* that is not in *B*, with the type *t* ⇔ M.3.3.2 or M.3.3.3 determines *t* for the construct of the declaration of *b* (M.3.1.2, M.3.1.7), or *t* is the type that the matched type of the pattern of the declaration of *b* gives to *b* where that pattern is no identifier pattern (§4.11), where the type of an identifier expression that names a name in *B* is the type of that name and no default type is applied; it is repeated until it adds none. A name *b* is defaulted with *t* ⇔ *b* is not in *B* and M.3.3.4 determines *t* for the construct of the declaration of *b*, with the default type of *b* in place of that construct in M.3.1.7. Defaulting applies where propagation adds none. It adds to *B* one binding, the first, in the order in which the bindings appear in the token sequence, of the bindings whose objects are automatic objects and that are defaulted with some *t*, with that *t*; where there is no such binding, it adds each name that a `const` declaration or a `static` declaration introduces and that is defaulted with some *t*, with its *t*. Propagation applies again after each defaulting. The determination ends where defaulting adds none. A binding keeps the type with which it entered *B*.

### M.3.2 Expected types (§5.12)

M.3.2.1 Synthesis determines *t* for *e* ⇔ the clause that introduces the form of *e* derives *t* from the types of the constructs within *e*. The form of *e* defines the default type *t* ⇔ that clause gives the default type *t* to that form.

M.3.2.2 *t* is supplied to *e* by an annotation ⇔ *e* is the initializer or the expression of a declaration whose type annotation is *t*.

M.3.2.3 *t* is supplied to *e* by an assignment ⇔ this specification requires the type of *e* to be assignable (§6.8) to *t*.

M.3.2.4 *t* is supplied to *e* by an implanted constant ⇔ *e* is the expression of an implanted constant that a protocol `impl` block provides, and *t* is the type that the protocol requires this implanted constant to bear.

M.3.2.5 *t* is supplied to *e* by an operation ⇔ M.3.4.5 supplies *t* to *e*.

M.3.2.6 *t* is supplied to *e* by a use site ⇔ *e* is the initializer or the expression of a declaration *d* that has no type annotation and that, where it is a `let` declaration, has an identifier pattern, and *t* is the type that checking determines for a use site of the name that *d* introduces.

M.3.2.7 *t* is supplied to *e* by an enclosing expression ⇔ *e* lies at a position *q* of an enclosing expression *e*′ for which checking determines a type *u*, this specification gives the type at *q* within the type of *e*′ as the type of *e* or as the common type of a set of expressions that includes *e*, and *t* is the type at *q* within *u*; where *q* is *e*′ itself, *t* = *u*. A protocol type is supplied to no construct. Where the type at *q* within *u* is the referent type of a slice reference type with element type *D*, *t* is `[D; N]` for *e* an array or repeat construction of length *N*, and no type is supplied to any other *e*. For the rules of M.3, a parenthesized expression is the expression it encloses.

M.3.2.8 *t* is supplied to *e* by a set ⇔ *e* ∈ *X*, a common type of *X* is required, none of M.3.2.2 to M.3.2.7 supplies a type to *e*, and synthesis of the common type of *X* determines *t*.

M.3.2.9 For the set *K* of the types that M.3.2.2 to M.3.2.8 supply to *e*: checking determines *t* for *e* ⇔ *K* = {*t*}; checking determines no type for *e* ⇔ *K* is empty; *e* is rejected where *K* has at least two members.

### M.3.3 Types of constructs (§5.12)

M.3.3.1 *e* has the type *t* ⇔ at least one of M.3.3.2 to M.3.3.4 holds for *t*.

M.3.3.2 Synthesis determines a type *s* for *e*, checking determines *t* for *e*, and *s* is assignable to *t* or *e* is a jump or a diverging expression (§7.11).

M.3.3.3 Exactly one of synthesis and checking determines a type for *e*, and that type is *t*.

M.3.3.4 Neither synthesis nor checking determines a type for *e*, and *t* is the default type of *e*, which the form of *e* defines or M.3.4.2 or M.3.4.4 gives.

M.3.3.5 *e* is rejected ⇔ there is no *t* such that *e* has the type *t*.

M.3.3.6 A type is determined for a construct by synthesis or by checking only where this determination lies in the least set of determinations that the rules of M.3.1 to M.3.5 close, with the default types applied as M.3.1.8 states for the types of bindings and, after the last defaulting of M.3.1.8, as M.3.3.4 states for the other constructs.

### M.3.4 Common types and operations (§5.12, §6.2.5, §6.9.7)

M.3.4.1 *Y* is the set of the members of *X* that are neither jumps nor diverging expressions (§7.11). The common type of *X* is *t* ⇔ *Y* is not empty and each member of *Y* has the type *t*. The requirement of a common type of *X* is satisfied ⇔ *Y* is empty or *X* has a common type.

M.3.4.2 *X* is not empty and *Y* is empty ⇒ synthesis of the common type of *X* is undetermined and its default type is `void`, as is the default type of each construct whose type is the common type of *X*.

M.3.4.3 *Y* is not empty ⇒ synthesis of the common type of *X* determines *t* ⇔ synthesis determines a type for at least one member of *Y*, and *t* is the type that it determines for each member of *Y* for which it determines one.

M.3.4.4 *Y* is not empty ⇒ the default type of the common type of *X* is *t* ⇔ for each member of *Y*, the type that synthesis determines for it or, where it determines none, its default type, exists and is *t*; the default type of each construct whose type is the common type of *X* is then also *t*.

M.3.4.5 *e* is an operand of an operation, synthesis determines no type for *e*, and *t* is the one type such that the rules of the operation admit *t* and no other type for *e*, given the types determined for the other operands and for the result of the operation ⇒ *t* is supplied to *e* by this item. *e* is the operand of a cast whose target type is a reference type, and *e* is integral (§5.12) ⇒ `uaddr` is supplied to *e* by this item (§6.9.7).

M.3.4.6 *e* is an array construction (§6.2.5) with at least one element expression, *X* is the set of its element expressions, and *t* is the default type of the common type of *X* ⇒ the default type of *e* is `[D; N]`, where `D` is *t* and `N` is the number of the element expressions.

### M.3.5 Omitted arguments (§5.12)

M.3.5.1 An argument that a path omits from the generic arguments of a generic declaration, where this specification takes from the path an instantiation of that declaration, is an omitted argument; so is an argument that an invocation omits from the generic arguments that its leading expression or its method calls for. In M.3.1 to M.3.4 an omitted argument stands for the argument that is found for it (M.3.5.9).

M.3.5.2 *i* is a local item that appears in a block, and *e* is *i* or lies within *i* ⇒ for each construct *e*′ within which *e* lies: *e*′ is *i* or lies within *i*.

M.3.5.3 A unit *U* is an expression, a `const` or `static` declaration, or an implanted constant that lies within no expression other than itself (M.3.5.2). The omitted arguments within *U* are found together.

M.3.5.4 Correspondence in *P* is the smallest relation among types and arguments such that: the two types of each pair of *P* correspond; two types that each correspond to a third correspond; and, for two corresponding instantiations of one generic declaration, their arguments in each place correspond. A type or an argument corresponds to an omitted argument *h* in *P* ⇔ it and *h* correspond in *P*.

M.3.5.5 For each expression of *U* that has an expected type *t*, where *t* or the type *s* that synthesis determines for the expression is or contains an omitted argument: *P* contains (*t*, *s*) where *t* or *s* is an omitted argument, and otherwise each (*t*, *u*) such that *s* is or decays to *u* by §8.2 and *t* and *u* instantiate one generic declaration.

M.3.5.6 For each composite pattern of *U* whose path contains an omitted argument: *P* contains the pair of the matched type and the type that the path denotes, or whose variant it denotes.

M.3.5.7 Two types or dependence arguments are the same argument ⇔ they are two instantiations of one generic declaration whose arguments in each place are the same argument; or they are two types that are the same type and are not both instantiations of one generic declaration; or they are two dependence arguments that have the same value in semantic analysis (§10.2); or they are two identifier expressions that name the same dependence parameter.

M.3.5.8 *h* is found with *v* under *P* and *F* ⇔ *h* has no argument in *F*; the arguments *a* that correspond to *h* in *P* and are such that *a* with the arguments of *F* in place neither is nor contains an omitted argument are at least one in number and are all the same argument; and *v* is one of them.

M.3.5.9 *F* is empty at first. The following is repeated until *F* does not change: each pair (*h*, *v*) such that *h* is found with *v* under *P* and *F* is added to *F*, all of them together. The found arguments are the pairs of *F* when it does not change.

### M.3.6 Constraints (§5.12)

M.3.6.1 An inferred type in none of the positions that M.3.1.1 lists is rejected.

M.3.6.2 A declaration whose pattern has no matched type is rejected.

M.3.6.3 *U* is rejected where an omitted argument of *U* has no argument among the found arguments.

M.3.6.4 *F* is the set of the found arguments, and *v* is the argument found for the omitted argument *h* ⇒ *U* is rejected where a type or an argument that corresponds to *h* in *P*, with the arguments of *F* in place, is not the same argument as *v*.

### M.3.7 Targets (§5.12, §7.7, §7.8)

M.3.7.1 The set of a target *l*, the target being a block that an `express` targets, an `if`, an `if let`, a `match`, a loop, or an `xlat?` or `arbit?` conditional, consists of the expressions that §7.3 to §7.8 and §6.11 give as the values of *l*, together with the value that each `break` or `express` that targets *l* and is reachable from *l* supplies to *l* (`void` for a `break` that carries none).

### M.3.8 Properties of type determination (informative)

M.3.8.1 The theorems of this subclause other than M.3.8.2 and M.3.8.6 concern the types that M.3.3 gives where no type in question contains an omitted argument.

M.3.8.2 Uniqueness &mdash; For each construct *e*, there is at most one type *t* such that *e* has the type *t*.

M.3.8.3 Proof sketch of M.3.8.2 &mdash; M.3.3.2 to M.3.3.4 exclude one another, since they differ in which of synthesis and checking determine a type. In each, the type is unique: *K* of M.3.2.9 has at most one member where *e* is not rejected, synthesis determines at most one type, and at most one default type is given to *e*, by its form, by M.3.4.2, or by M.3.4.4.

M.3.8.4 Procedure &mdash; Let no type that occurs contain an omitted argument. Then *e* has the type *t* ⇔ the first of the following that applies gives *t*, and *e* is rejected ⇔ the first that applies rejects it: (1) where synthesis determines a type *s* and checking determines a type *c*, *t* = *c* where *s* is assignable to *c* or *e* is a jump or a diverging expression, and *e* is rejected otherwise; (2) where exactly one of synthesis and checking determines a type, *t* is that type; (3) where *e* has a default type (M.3.3.4), *t* is that type; (4) in every other case *e* is rejected.

M.3.8.5 Same argument &mdash; Let a procedure decide whether two dependence arguments have the same value in semantic analysis. Then recursion on the structure of two types or dependence arguments decides whether they are the same argument.

M.3.8.6 No omitted arguments left &mdash; Let a unit have omitted arguments and be not rejected. Then no type that M.3 determines for a binding of the unit contains an omitted argument.

M.3.8.7 Proof sketch of M.3.8.6 &mdash; An argument found for an omitted argument neither is nor contains one once the arguments found before it are in place (M.3.5.8), a pair once added to *F* is not removed (M.3.5.9), and each omitted argument that the unit contains is found (M.3.6.3). So, by induction on the order in which the pairs are added to *F*, with the found arguments in place (M.3.5.1) no type of a binding of the unit contains an omitted argument.

M.3.8.8 One traversal &mdash; Let the record of *e* have one entry for each construct within *e*, holding the synthesis of that construct (M.3.2.1), its default type, and whether it is a jump or a diverging expression. The types that M.3.3 determines for the constructs of *e*, obtained by passing the expected types from *e* down to the constructs within it and consulting the record for what lies below each construct, are those that M.3.3 determines for them without the record.

M.3.8.9 Proof sketch of M.3.8.8 &mdash; The record is built by recursion on the constructs of *e*, each entry from the entries of the constructs within it. A traversal that passes the expected types down obtains from the entries the answers that M.3.3 obtains from the synthesis.

## M.4 Reference chains

This subclause states as formulas some of the definitions and constraints of §8.1.1 to §8.1.4.

The symbols *o*, *p*, *q* stand for objects, *i* for the index of a parameter, *j*, *k*, *l*, *m* for numbers, *r*, *s* for managed references, *u*, *v*, *w* for places, *P*, *Q* for loci, *σ*, *τ* for paths, *e* for an evaluation, *L* for a loop, and *a*, *b*, *t* for names of routes. M.4.1 to M.4.3 are read within one body, a subroutine body or a translation-time expression. Throughout M.4 the elements of an array are deemed one object, and all immortal objects one object *Z*; a type parameter is deemed the type that §8.1.1 states it stands for.

### M.4.1 Dependence (§8.1.1)

M.4.1.1 The **place** (*o*, *k*) is what *o* holds where *k* = 0, what is directly behind *o* where *k* = 1, and what is further behind where *k* = 2; a greater *k* is deemed 2.

M.4.1.2 For each place *u*: *H*(*u*) is the set of the references on which what is at *u* depends; *S*(*u*) is that for what is stored into *u* through a reference; and *D*(*u*) is that for what is so stored into *u* or into a place *v* with *v* ≺ *u*, directly or through other places. *u* ≺ *v* relates two places as M.4.1.3 and M.4.1.7 state.

M.4.1.3 (*q*, *l*) takes (*p*, *k*) ⇔ for each *j*: *H*(*p*, *k* + *j*) ⊆ *H*(*q*, *l* + *j*), and, where *l* + *j* ≥ 1, (*p*, *k* + *j*) ≺ (*q*, *l* + *j*).

M.4.1.4 An operand reached through *m* references after the last unmanaged one, the first of them held by *o*, is at (*o*, *m*). An operand that names *p* and is reached through no reference is at (*p*, 0). An unmanaged reference, what lies directly behind one, and what `instruct` stores are at no place.

M.4.1.5 A reference expression that makes *r*, held by *q*, from an operand at *u*: *r* ∈ *H*(*q*, 0); *H*(*w*) ⊆ *H*(*q*, 0) for each place *w* that holds a reference on the way to the operand; and (*q*, 1) takes *u*. Where the value that a literal, a constant, or a crossing yields is, or holds, a managed reference of reference-bearing referent type to an immortal object, and *q* holds that reference: (*q*, 1) takes (*Z*, 0).

M.4.1.6 A **put** of (*p*, *k*) into (*q*, *l*) is, where *l* = 0, that (*q*, 0) takes (*p*, *k*), and, where *l* ≥ 1, the following for each *j*: *H*(*p*, *k* + *j*) ⊆ *S*(*q*, *l* + *j*), and, where *j* ≥ 1, *D*(*q*, *l* + *j*) ⊆ *S*(*p*, *k* + *j*). A load, a copy, a transfer, and a store of a value of a type that is or has as a constituent a managed reference type are each a put of the source place into the receiving place. No other load, copy, transfer, or store is a put.

M.4.1.7 *u* ≺ *v* ⇒ *S*(*v*) ⊆ *S*(*u*) ∧ *D*(*u*) ⊆ *D*(*v*). For each *u*: *S*(*u*) ⊆ *D*(*u*) ⊆ *H*(*u*).

M.4.1.8 The nine sets *H*(*Z*, *k*), *S*(*Z*, *k*), and *D*(*Z*, *k*), for *k* from 0 to 2, are equal to one another.

M.4.1.9 The sets of the places and ≺ are the least that satisfy M.4.1 and M.4.3.1 to M.4.3.3, all statements of the body taken together.

### M.4.2 Protection (§8.1.2)

M.4.2.1 A locus is (*o*, *σ*), each step of the path *σ* being a field or a dereference.

M.4.2.2 (*o*, *σ*) overlaps (*p*, *τ*) ⇔ *o* = *p* ∧ (*σ* is a prefix of *τ* ∨ *τ* is a prefix of *σ*).

M.4.2.3 Take the references through which an operand is reached after the last unmanaged one. Where none of them is copyable, they are its way. Otherwise the way begins at a copy of the last copyable one, and the locus of the operand begins at that copy. What lies directly behind an unmanaged reference has no locus.

M.4.2.4 *r* is still used at a point at or after the expression that makes it ⇔ some *o* with *r* ∈ *H*(*o*, *k*) for some *k* is a holder at that point or later, or M.4.2.5 applies.

M.4.2.5 *r* is made in *L* from a locus that starts outside *L*, *o* is a holder not destroyed within *L*, and *r* ∈ *H*(*o*, *k*) ⇒ *r* is still used throughout *L*.

M.4.2.6 Let an evaluation make *r* from *P* = (*o*, *σ*), and *e* be any evaluation, that one and others of the same expression included, at whose point *r* is still used, a matching performing its transfers at the point where it ends. For no *τ*: *e* transfers from (*o*, *τ*). For no *Q* that overlaps *P*: *e* stores into *Q* and *r* is exclusive; or *e* makes a reference *s* from *Q*, that making not being the one of *r*, and *r* or *s* is exclusive.

M.4.2.7 For each *p*, each holder *o* that is still one when *p* is destroyed, and each *k*: no reference in *H*(*o*, *k*) was made from a locus that starts at *p* and has no dereference.

### M.4.3 Calls (§8.1.3)

M.4.3.1 An invocation has an object *α*<sub>*i*</sub> for each parameter index *i* and an object *β*. The argument for parameter *i* is copied or transferred into (*α*<sub>*i*</sub>, 0), and the result from (*β*, 0) into the place that receives it. In the invoker, *α*<sub>*i*</sub> is a holder during the invocation and is destroyed when it ends, and *β* is a holder until the result has been copied or transferred from it and is then destroyed. In the body of a subroutine, (*p*, 0), *p* being the object of parameter *i*, takes (*α*<sub>*i*</sub>, 0); what the body returns is copied or transferred into (*β*, 0); and *α*<sub>*i*</sub>, *β*, and *Z* remain holders until every object of the body, its parameters’ too, is destroyed.

M.4.3.2 In a route, parameter *i* written with *k* asterisks names (*α*<sub>*i*</sub>, *k*), `return` with *k* asterisks names (*β*, *k*), and `static` names (*Z*, 0). With `...` after the asterisks it names that and each greater *k*.

M.4.3.3 For each route, each name (*o*, *k*) of each of its sources, and each name (*q*, *l*) of its target: the invocation puts (*o*, *j*) into (*q*, *l*) for each *j* from *k* to 2. An invocation makes these puts and no other dependence in its invoker.

M.4.3.4 A **marker** is a reference that only this item puts into a set. For the body of a subroutine, M.4.1 is solved twice: for the body, giving the **body solution**, and for the puts of M.4.3.3 for the routes of the signature on *α*<sub>*i*</sub>, *β*, and *Z* in place of the body, giving the **route solution**. In both, each of *H*, *S*, and *D* of each place of each *α*<sub>*i*</sub>, of *β*, and of *Z* contains a marker of its own. Each marker that is in one of these sets in the body solution is in that set in the route solution.

### M.4.4 Signatures (§8.1.4)

M.4.4.1 A signature with no `routes` clause whose result type is, or has as a constituent, a managed reference type has one route, whose sources name (*α*<sub>*i*</sub>, *k*) for each *i* and each *k* and whose target names (*β*, 0).

M.4.4.2 For a signature and a name *t*, let *G*(*t*) be the set of the names *a* such that some route has *a* among the names of its sources and *t* among the names of its target (M.4.3.2). Two signatures have the same routes ⇔ *G*(*t*) is the same for both, for each *t*, where both are substituted and each that has no `routes` clause is then given the route of M.4.4.1.

### M.4.5 Properties of the constraints (informative)

M.4.5.1 An access **goes by** the object accessed where made through no reference, by what the last reference goes by where through managed ones, and by nothing through an unmanaged one. A managed reference goes by what the access to its operand goes by or, having no operand, by its referent.

M.4.5.2 Reading a reference to reach what it designates is a load of it. A load that goes by something yields the reference in its place where the last store to place it went by the same. Every other load yields a new one; where it is exclusive, that load places it there.

M.4.5.3 A managed reference is **checked** where a literal, a constant, or a reference expression other than a reinterpretation makes it, its operand not lying directly behind an unmanaged reference. A copy or a transfer that the programme determines (§2.1) yields the reference that it takes. Every other managed reference is **unchecked**, goes by itself, and is made from no other.

M.4.5.4 A use of a reference is a load of it or an access through it. It is **wanted** from its making until the last use of it or of one made from it.

M.4.5.5 An execution is **vouched for** where:

&mdash; each unchecked reference, while wanted, refers to an object of its referent type whose object lifetime, where it has one, has not ended; where it is exclusive, every access overlapping that object goes through a reference; and no wanted managed reference overlaps it where neither is made from the other, one is exclusive, and the other permits stores;

&mdash; each store through an unmanaged reference writes into no object whose object lifetime has ended, writes a managed reference only where an object of its type lies or none does, writes nothing else over one, and changes no discriminant of a variant that can hold one.

M.4.5.6 In these theorems an execution is what one execution context performs in an execution of a conforming programme, and an object lifetime ends where it ends in the latter. The programme is without `express`, `trap`, a store that only field mutability permits, an object holding a managed reference before the execution, or a use, through an unmanaged reference, of part of an array as another type than its element’s.

M.4.5.7 Safety &mdash; Take the longest initial part of an execution, in its programme order, in which:

&mdash; the context performs what the programme determines (§2.1) and what §2.5 adds, and nothing else;

&mdash; each invocation through a subroutine pointer reaches a subroutine of its type, and no capacity limit of the environment is exceeded;

&mdash; each load of a managed reference, or of a discriminant of a variant that can hold one, is from an initialized object and reads at each cell what the last write to that cell in that part placed there.

Where that part, taken as a whole execution, is vouched for, no access in it goes through a managed reference whose referent’s object lifetime has ended; and no store or transfer in it, other than one through an unmanaged reference, overlaps a wanted exclusive reference’s referent except through it or a reference made from it.

M.4.5.8 Invocations &mdash; Replace each invocation that has a body by that body, with new parameter objects, unless it reaches a subroutine that invokes itself. The result satisfies M.4.2, and each body so unfolded makes no dependence, among what its invoker sees, beyond its signature’s routes.
