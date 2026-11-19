# M. Mathematical model

This annex is normative, except the subclauses that it marks informative. It states as formulas definitions and constraints of §2.3, §5.12, and §8.1.

## M.1 Conventions

M.1.1 A normative formula of this annex states a definition or constraint of the body clause that the heading of its subclause names. A symbol of a formula is a term that a clause of the body or an item of this annex defines, or a variable. A variable stands for a thing of the kind that the formula says it is, as *o* for an object and *r* for a reference. The terms that M.1.5, M.2.6, M.3.7, and M.4.5 define are terms of the informative subclauses of this annex only.

M.1.2 The symbols ∧, ∨, ¬, ⇒, and ⇔ stand for conjunction, disjunction, negation, implication, and equivalence. The symbol ¬ binds more tightly than ∧, ∧ more tightly than ∨, ∨ more tightly than ⇒, and ⇒ more tightly than ⇔. The symbols ∈, ∉, ∪, ∩, and ⊆ stand for membership, its negation, union, intersection, and inclusion of sets, and {…} forms a set, “:” reading “such that”. The symbols = and ≠ stand for identity and its negation, + for the sum of numbers, ≥ for their order, and min(*k*, *l*) for the lesser of two numbers. The symbol *ι*<sub>*a*</sub> is the one §2.2.1 defines.

M.1.3 A formula of the form “for each *X*: *P*” states *P* of every *X*, and “for some *X*: *P*” states *P* of at least one *X*. The statement *P* runs to the end of the item. A semicolon separates parts of one item, each of which is stated.

M.1.4 An item is a numbered paragraph. An item that refers to a formula that a body clause carries restates nothing.

M.1.5 A theorem of this annex is a statement about its definitions. Where one does not hold, this specification is defective. A **proof sketch** is the outline of an argument that such a theorem holds. Both stand only in a subclause that is marked informative.

## M.2 The ordering of τ

This subclause states as formulas the definitions and the constraints of §2.3. A symbol that an item of this subclause first writes is the one that the item defines. A fence in this subclause is an execution ordering fence. In it, *x*, *y*, *z*, and *j* are evaluations, *J* is a joint access, *p*, *q*, and *l* are parts, *s* is a point of an evaluation, *w* is a write, *a* is a cell, *e* is an execution context, *T* is a point of the order of happening, *k* and *m* are kinds, and *o* is an outcome, success or failure. *p* ∈ *x* states that *p* is a part of *x*, *p* <<sub>h</sub> *q* that *p* happens before *q*, and *x* <<sub>po</sub> *y* that *x* is earlier than *y* in the programme order of one context.

### M.2.1 Parts and happening (§2.3)

M.2.1.1 A joint access *J* is one evaluation; its parts are a load part and, where it stores, a store part. An atomic access outside a joint access is one evaluation, and any other access is one evaluation for each read or write it performs, or one evaluation where it performs none. An evaluation that is no joint access has one part.

M.2.1.2 kinds(*J*) = kinds(*p*) = {load, store} for *p* ∈ *J*. For *x* of no joint access and *p* ∈ *x*, kinds(*x*) = kinds(*p*) has load where *x* reads, and store where *x* writes.

M.2.1.3 <<sub>h</sub> is a strict total order on the parts of the execution. Every part of every evaluation of the execution is one of them. The load part of *J* <<sub>h</sub> the store part of *J*.

M.2.1.4 early(*p*) ⇔ for some *x*, *y*, and *q* with *p* ∈ *x* and *q* ∈ *y*: *y* <<sub>po</sub> *x* ∧ *p* <<sub>h</sub> *q*.

M.2.1.5 An atomic store, and the store part of *J*, makes one write of all its cells (§2.2.4). For each part *p* that reads and each cell *a* it reads: obs(*p*, *a*) = *ι*<sub>*a*</sub>, or obs(*p*, *a*) is a write of *a* made by a part *q* with *q* <<sub>h</sub> *p*; and *p* yields at *a* the symbol that obs(*p*, *a*) places there. obs(*x*, *a*) = obs(*p*, *a*) for the part *p* ∈ *x* that reads.

### M.2.2 Early parts (§2.3.1)

M.2.2.1 *x* tied *y* ⇔ *x* <<sub>po</sub> *y* ∧ (*x* and *y* access a common cell, or *x* and *y* are of fences, for the same ordering property, or for some (*k*, *m*): (*y* is of a fence, for (*k*, *m*), and *k* ∈ kinds(*x*)) or (*x* is of a fence, for (*k*, *m*), and *m* ∈ kinds(*y*))).

M.2.2.2 alike(*p*, *q*) ⇔ (*p* is of a σ operation ⇔ *q* is) ∧ ((*p* and *q* are of fences, for the same ordering property, and of fences that both or neither have (store, load)) ∨ (*p* and *q* are of accesses and their kinds, cells, and operand values are the same) ∨ (*p* and *q* are of evaluations that access nothing and are no fence, and their operations and operand values are the same)). The operands of the parts of a joint access are those that §2.3.4 gives.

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

M.2.3.1 A fence is one evaluation for each ordering property it has, those standing in <<sub>po</sub> in the order (load, load), (store, store), (load, store), (store, load). For *x* an evaluation that accesses nothing and is no fence: *q* <<sub>h</sub> *p* for every *z* <<sub>po</sub> *x*, every *q* ∈ *z*, and every *p* ∈ *x*.

M.2.3.2 A write of M.2.3 is a write that an evaluation makes. For each context *e* the sets *H* (the writes conveyed to *e*), *B* (its antecedents), *L* (its load antecedents), and *R* (its store antecedents), and for the programme the set *P* (published), begin empty. *M* is the set of writes *e* has made, and *O* the set of writes other contexts have made.

M.2.3.3 A part of *e* that observes a write *w*: *H* gains *w* and conv(*w*). A part of *e* that makes a write *w*: *H* gains *w*, and conv(*w*) = {*w*} ∪ *R* ∪ *Q*. Where the part is the store part of a joint access that fails, with load part *l*, *Q* is the union of conv(obs(*l*, *a*)) over the cells *a* that *l* reads at which obs(*l*, *a*) is no initial write; otherwise *Q* is empty.

M.2.3.4 An evaluation of a fence of *e* for an ordering property has the effect given below for that property or, where the fence has (store, load), that given for (store, load):

&mdash; (load, load): *L* gains *H* ∩ (*P* ∪ *O*).

&mdash; (store, store): *R* gains *M*.

&mdash; (load, store): *R* gains *H* ∩ *O*.

&mdash; (store, load): *H* gains *P*; then *P*, *B*, and *R* each gain *H*.

M.2.3.5 For *x* of no joint access that reads, and for a joint access *x* at its load part, la(*x*) = *L* ∪ *B*. pre(*x*) is la(*x*) where *x* is of no joint access and reads; *R* ∪ *B* at *x* where *x* is of no joint access and writes; and, where *x* is a joint access, la(*x*) together with, where it stores, *R* at its store part. ant(*x*) is *B* at the first part of *x*.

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

M.2.6.1 The theorems of this subclause concern plain programmes and, of their complete executions (M.2.6.2), those that comprise finitely many evaluations. A programme is **plain** where each of its joint accesses is a compare-and-swap (§8.6); where each of its σ operations is the entry or the last return of an execution context; where each access names at least one cell; and where what each evaluation performs, with the values it names, is determined by the values that the accesses before it in the programme order of its execution context yielded. In this subclause a value lies in a set of symbols where each symbol that represents it lies in the set, and an access is an evaluation that reads or writes.

M.2.6.2 An execution is **complete** where it comprises every evaluation of each of its execution contexts. The **summary** of a complete execution comprises, for each access of each execution context, the value that it yielded, for each joint access, whether it succeeded, and, for each cell, the symbol that the last write to the cell in the cell order places.

M.2.6.3 A **sequential performance** of a plain programme performs evaluations of its execution contexts, from the first of each, one after another, those of each execution context in its programme order, each evaluation as a whole, a joint access with both its parts in one step; in it a read yields at each cell it reads the symbol that the last write to that cell before it places, or the symbol of the initial write of the cell where there is none; and a joint access succeeds only where the value its load part observes satisfies the condition its rule states, and performs no store where it fails. An **interleaving** is a sequential performance that comprises every evaluation of each execution context, and a **partial interleaving** is one that comprises finitely many evaluations of each.

M.2.6.4 Values &mdash; Let *S* be a set of symbols that contains the initial symbol of each cell and that the operations of a plain programme do not leave: where the symbols that an evaluation reads, and the values that the accesses before it in the programme order of its execution context yielded, lie in *S*, the symbols that it places and the value that it yields lie in *S*. Then, in each execution of the programme that M.2.6.1 describes, each symbol that a write places and each value that an evaluation yields lies in *S*.

M.2.6.5 In a sequential performance, two accesses of different execution contexts, the first performed before the second, **conflict** where they name a cell in common and one of them writes. A **guard** is a fence with all four ordering properties, as the fences of the lock of §8.4.2 are not. The two accesses are **ordered by guards** where the first, the evaluations of a guard of its execution context, those of a guard of the other, and the second are performed in that order. A joint access counts here as one access, which reads and, where it stores, writes. A **race** of a sequential performance is a pair of accesses that conflict, that do not both stand immediately between two guards in programme order, and that are not ordered by guards. A plain programme is **race-free** where no interleaving and no partial interleaving of it has a race.

M.2.6.6 Race-free programmes &mdash; Each complete admissible execution of a race-free plain programme has the summary of an interleaving of the programme.

M.2.6.7 Write-back &mdash; Let a plain programme be race-free. For each complete admissible execution of the programme, there is a complete admissible execution of the programme in which no joint access that fails has a store part, with the same summary.

M.2.6.8 Proof sketch of M.2.6.4 &mdash; Proceed by induction along <<sub>h</sub>. A part that is not early places what the programme computes from values that the execution has yielded, and those lie in *S*. For an early part *p*, M.2.2.7 states cert(⟨⟩, ready<sub>*p*</sub>). Choose, evaluation by evaluation, a run that yields symbols of *S* wherever M.2.2.4 and M.2.2.10 leave them free; by induction on cert, it comes to an evaluation ready for *p*. By induction along the run, each value yielded in it lies in *S*, an evaluation about whose point a load assumption is made taking, at each cell that the evaluation of M.2.2.10 accesses, a symbol that it places or yields, and at every other cell a symbol of *S*. So the part alike *p* places symbols of *S*, and *p* places the same. The store part of a joint access that fails places what its load part observed.

M.2.6.9 Proof sketch of M.2.6.6 &mdash; In the execution, two accesses are ordered by guards as M.2.6.5 has it, with happening in place of performing. Proceed by induction on a point *T* of the order of happening, to show that two accesses of different execution contexts that conflict, and do not both stand immediately between two guards, are ordered by guards wherever the parts by which they conflict have both happened before *T*.

&mdash; The **replayed** accesses at *T* are those of each execution context before which, in its programme order, every evaluation has happened by *T* (M.2.1.3), and whose own first part has happened before *T*. They are performed again as a partial interleaving (M.2.6.3), in an order that keeps programme order, the order by guards, and the cell orders, and need not keep the order of happening. These three have no cycle together. A step of programme order with no guard in it leaves an access that does not stand immediately between two guards, so, by the induction, every conflict that leads into that access is ordered by guards, and the order by guards runs on through the step. What is left of a cycle are steps of the order by guards and conflicts of accesses that both stand between guards. The common order has each such conflict and, since a guard publishes writes and makes them antecedents (M.2.4.6, M.2.4.7), each such step from an access that writes other than by storing back; past any other access, the conflict into it reaches what follows it by guards.

&mdash; Values are compared as symbols, and writes are not. An evaluation that observed a write of a failed joint access reads in the replay the symbol that the load part of that joint access observed (M.2.5.2), and each replayed evaluation that reads yields what it yielded in the execution.

&mdash; Let a part that happens at *T*, of an access *a*, break the claim with an access *b*. Where *a* can itself be performed again, each evaluation before it having happened, and *b* stands immediately between two guards, both are put into the replay, which is then completed and has a race, and no execution context is run ahead.

&mdash; Otherwise, the execution context of each of *a* and *b* that is not in the replay, of one of them or of both, is run forward from the replay, one after the other, passing no guard. What it performs agrees, place by place in programme order, with what that context has done early, since the context is certain to come to an evaluation that takes an early part (M.2.2.7), and this run is one way it goes; or else a first evaluation that reads yields another symbol, and then there is a write to its cell that no guards order with it, which is a race.

&mdash; In every run the evaluations before one ready for an early part, and tied to it, are done (M.2.2.6, M.2.2.7), so a run takes the part at the same evaluation (M.2.2.3). What an evaluation about whose point a load assumption is made yields in a run is the symbol that M.2.2.10 gives it. The values of the run permit what the outcome assumptions assume, and the run does as assumed (M.2.5.4).

&mdash; When the runs have reached the two accesses, no guard orders them, which is a race. The programme is race-free, so the claim holds at *T*.

&mdash; At the last point every two such accesses are ordered by guards, so the cell orders and programme order have no cycle together (M.2.4). A linear extension of them is an interleaving, and its summary is that of the execution.

&mdash; Where the programme sets no common bound on the evaluations of its execution contexts, the execution ends within some number of evaluations of each. Each certainty that M.2.2.7, M.2.2.8, and M.2.5.4 state is reached within some number of evaluations in every run, whatever loops do beyond: this follows by induction on cert (M.2.2.5), since no σ operation of a plain programme stands between the entry and the last return of its execution context, and an evaluation that reads has finitely many symbols to yield, *Γ* being finite (§1.2). The programme is cut after the greater of the two numbers, with a guard appended at the cut wherever the values yielded differ from those of the execution, so that the cut makes no race. The interleaving found for the cut programme is one of the programme. Race-freedom is asked of partial interleavings too (M.2.6.5), since a programme can have schedules that never complete.

M.2.6.10 Proof sketch of M.2.6.7 &mdash; Every interleaving of a plain programme is an admissible execution in which no joint access that fails has a store part. Perform its evaluations one after another, each with all its parts: no part is early and no assumption is made. Take the order of performance for every cell order and for the common order. Every write that an evaluation observes, every one in its pre, every one that it conveys besides its own, and every antecedent that it stands after were made before that evaluation, and the last write to a cell before an evaluation that reads it is the one that evaluation observes; so the items of M.2.4 hold. By M.2.6.6 the given execution has the summary of an interleaving, and the statement follows.

## M.3 Type inference

The symbols *a*, *b*, *n* stand for nodes, *e*, *v* for constructs, *d* for a declaration, *f* for a form, *S* for a state, and *q* for a requirement.

### M.3.1 Nodes, forms, and states (§5.12)

M.3.1.1 A **node** stands for a type. ty(*e*) is the node of an expression *e* that is neither a jump nor a diverging expression; ty(*d*) of a binding, `const`, `static`, or implanted constant *d*; ty(*p*) of the value to which a pattern *p* is applied; om(*h*) of an omitted argument *h*; wr(*o*) of a type or dependence argument *o* that the source text writes; st(*t*, *u*) of a type *t* that a signature or a field declaration states, at a use *u* of it; and *n*.*i* of the component of *n* at position *i*, where a relation, a requirement, or M.3.4.2 names it.

M.3.1.2 A **form** is a built-in type, a declared type, a type parameter, a protocol, or a dependence argument. It is also an array form, an anonymous struct form of a given arity, or a subroutine pointer form of a given arity, fixed also by each item that §5.10 compares, the types apart. It is also a reference form (*τ*, *μ*, *κ*), of a tribe *τ*, modifiers *μ*, and *κ* ∈ {one, slice}. The referent type of a slice reference is an array form whose component 1 is the **carried length**, a dependence argument that no source text writes. The component 0 of a reference form is its referent type, or for *κ* = slice its element type; the components 0 and 1 of an array form are its element type and its length, and those of any other form its arguments in order (§4.10).

M.3.1.3 A **state** *S* is (≈, form, *F*): ≈ is an equivalence on nodes with *a* ≈ *b* ⇒ *a*.*i* ≈ *b*.*i*; form is a partial function on the classes of ≈; and *F* is a set of pairs (*q*, *w*) of a requirement that has fired, *w* ∈ {yes, no}; *q* ∈ *F* ⇔ (*q*, *w*) ∈ *F* for some *w*. det(*a*) ⇔ form(*a*) is defined; ref(*a*) ⇔ form(*a*) is a reference form. A predicate that the text states of a node holds of each node of its class.

M.3.1.4 *S* ⊑ *S*′ ⇔ ≈ ⊆ ≈′ ∧ *F* ⊆ *F*′ ∧ (for each *a*: det(*a*) in *S* ⇒ form′(*a*) = form(*a*)).

M.3.1.5 A **unit** is a subroutine body, a `const` or `static` declaration, an implanted constant, or an outermost expression that lies within none of these, without the units within it. M.3.2 to M.3.6 are applied to one unit at a time, after each unit that declares what it names with a type not written in full. The translation unit is rejected where a unit is, or where a unit would so come after itself.

### M.3.2 Relations (§5.12)

M.3.2.1 The **relations** of a state are those that this specification states of the types that its nodes stand for, and those that each pair of *F* adds (M.3.2.2). eq(*a*, *b*) ⇔ *a* and *b* are equated; has(*a*, *f*) ⇔ *a* has the form *f*; fl(*a*, *b*) ⇔ *a* flows to *b*; lit(*a*) ⇔ *a* is the type of a numeric literal; def(*a*, *t*) ⇔ *a* has the default type *t*; none(*a*) ⇔ *a* is the type of a binding that receives no value; cast(*a*) ⇔ *a* is the type of the operand of a cast to a reference type.

M.3.2.2 A **requirement** *q* depends on the outermost form of a type. Its **subject** is the node of that type, after reference transparency where its clause applies it; ready(*q*, *S*) ⇔ it can apply in *S*; and it adds relations, among them, for a pattern, `+`, and `-`, those that hold where the subject is taken as no reference (*w* = no).

### M.3.3 Common types (§5.12, §6.8)

M.3.3.1 A **descriptor** (*τ*, *μ*, *κ*, *ρ*) is a reference form with *ρ*, what is known of its component 0: unknown, an array of length *ℓ*, a protocol *P*, or another type; an undetermined *ℓ* is the class of that array’s component 1, a length of its own. desc(*a*) is that of a determined reference *a*.

M.3.3.2 For a nonempty set *K* of descriptors, with *L* the lengths of its arrays where *κ* = one: J(*K*) = (*τ*, *μ*, *κ*, *ρ*), where *τ* is the tribe of all where there is one, `%` where one is `%`, and `&` otherwise; atomic ∈ *μ* ⇔ atomic is in some member; volatile ∈ *μ* ⇔ volatile is in some member; mut ∈ *μ* ⇔ mut is in every member; *κ* = slice ⇔ (some member is a slice) ∨ *L* has two lengths; and *ρ* is the protocol *P* where each member has *P*, *ℓ* where *κ* = one and *L* = {*ℓ*}, another type where *κ* = one and a member has one, and unknown otherwise.

M.3.3.3 J(*K*) is undefined where *K* is empty, where a member has a protocol that another has not, where *κ* = one and one member has an array and another another type, and where *κ* = slice and a member of *κ* = one has a protocol or another type.

### M.3.4 Closure (§5.12)

M.3.4.1 pos(*S*) adds to *S*, all at once, each of the following:
eq(*a*, *b*) ⇒ *a* ≈ *b*; has(*a*, *f*) ⇒ form(*a*) = *f*; *a* ≈ *b* ⇒ *a*.*i* ≈ *b*.*i*;
fl(*a*, *b*) ∧ (lit(*a*) ∨ lit(*b*) ∨ det(*a*) ∧ ¬ref(*a*) ∨ det(*b*) ∧ ¬ref(*b*)) ⇒ *a* ≈ *b*; cast(*a*) ∧ lit(*a*) ⇒ form(*a*) = `uaddr`;
ready(*q*, *S*) ⇒ (*q*, yes) ∈ *F*.

M.3.4.2 For fl(*a*, *b*) ∧ ref(*a*) ∧ ref(*b*), pos(*S*) adds also, proto(*n*) meaning that form(*n*) is a protocol:
*κ*(*a*) = slice ∧ *κ*(*b*) = slice ⇒ *a*.0 ≈ *b*.0;
*κ*(*a*) = one ∧ *κ*(*b*) = slice ∧ *a*.0 is an array ⇒ *a*.0.0 ≈ *b*.0;
*κ*(*a*) = one ∧ *κ*(*b*) = one ∧ det(*b*.0) ∧ (¬proto(*b*.0) ∨ proto(*a*.0)) ⇒ *a*.0 ≈ *b*.0.

M.3.4.3 bare(*S*) adds *a*.0 ≈ *b*.0 for each fl(*a*, *b*) with ref(*a*), ref(*b*), *κ*(*a*) = *κ*(*b*) = one, and ¬det(*b*.0), and *a* ≈ *b* for each fl(*a*, *b*) with ¬det(*a*), *a* the type of an expression or block to which the types of the values it yields flow, and a written type in the class of *b*.

M.3.4.4 cl(*S*) is the state reached by applying pos while it changes the state, then bare, and both again, until neither changes it.

### M.3.5 Determination (§5.12)

M.3.5.1 cnd is the least set with: *a* ∈ cnd ⇔ ¬det(*a*) ∧ ¬lit(*a*) ∧ (for some *b*: fl(*b*, *a*) ∧ (det(*b*) ∨ *b* ∈ cnd)).

M.3.5.2 *a* **waits** ⇔ *a* ∈ cnd ∧ *a* is the subject of a *q* ∉ *F*. wt is the least set with: *a* waits ⇒ *a* ∈ wt; and *a* ∈ wt ∧ fl(*b*, *a*) ∧ *b* ∈ cnd ⇒ *b* ∈ wt. take is the set of the *a* ∈ cnd with: fl(*b*, *a*) ∧ ¬(*b* ≈ *a*) ⇒ det(*b*). Where that set is empty, take = wt, and where wt is empty too, take = cnd. *σ*<sub>0</sub> is defined nowhere. *σ*<sub>*k*+1</sub>(*a*) = J({desc(*b*) : fl(*b*, *a*) ∧ det(*b*)} ∪ {*σ*<sub>*k*</sub>(*b*) : fl(*b*, *a*) ∧ *σ*<sub>*k*</sub>(*b*) defined}), for *a* ∈ take, and *σ*<sub>*k*+1</sub> is defined nowhere else. sol is the first *σ*<sub>*k*</sub> with *σ*<sub>*k*+1</sub> = *σ*<sub>*k*</sub>. The unit is rejected where J of a nonempty set is undefined.

M.3.5.3 *I*<sub>2</sub>(*S*) = cl(*S* with form(*a*) the form of sol(*a*), and form(*a*.0) = *P* where sol(*a*) has the protocol *P*, for each *a* where sol is defined).

M.3.5.4 *I*<sub>3</sub>(*S*) = cl(*S* with *a* ≈ *b* for each fl(*a*, *b*) with ¬det(*a*) ∨ ¬det(*b*)).

M.3.5.5 *I*<sub>4</sub>(*S*) = cl(*S* with (*q*, no) ∈ *F* for each *q* ∉ *F* that has a case no and whose subject is undetermined).

M.3.5.6 *I*<sub>5</sub>(*S*) = cl(*S* with *a* ≈ *h* for each method invocation *q* ∉ *F* and each determined *a* to which §9.2.1 applies its procedure for *q*, where the blocks that offer the method to *a* (§5.12) are at least one and all on the type *h*).

M.3.5.7 A default type of *a* is **strong** where something other than an integer literal gives it. Let *H* be the undetermined classes with a default type that are not, and do not lie within, the class of ty(*d*) for a `const`, a `static`, or an implanted constant *d*, and that are no component, at any depth, of such an *a* to which blocks on several types offer the method; *P* those of *H* that are the subject of a *q* ∉ *F*, or *H* where there is none; and *U* those of *P* with a strong default type, or *P* where there is none. *I*<sub>6</sub>(*S*) = cl(*S* with each *a* ∈ *U* given its strong default type, or `saddr` where it has none). The unit is rejected where *a* has two strong default types.

M.3.5.8 *I*<sub>7</sub>(*S*) = cl(*S* with `void` as the form of each undetermined *a* with none(*a*)).

M.3.5.9 next(*S*) = *I*<sub>*i*</sub>(*S*) for the least *i* ∈ {2, …, 7} with *I*<sub>*i*</sub>(*S*) ≠ *S*. *S*<sub>0</sub> is cl of the state with no pairs; *S*<sub>*n*+1</sub> = next(*S*<sub>*n*</sub>). The **solution** *S*\* is the first *S*<sub>*n*</sub> for which next is not defined.

### M.3.6 Constraints (§5.12)

M.3.6.1 The unit is rejected where a class would have two forms, where a literal’s class would have a form that is no numeric type for that literal, and where a fired requirement names a field, block, or form that is not there.

M.3.6.2 In *S*\*: each *q* is in *F*; each node of the text and each component of it is determined; and no class is a component of itself, directly or through components.

M.3.6.3 In *S*\*: fl(*a*, *b*) ⇒ the type of *a* is assignable to the type of *b*.

M.3.6.4 Two dependence arguments that are compared shall have the same value (§10.2) or name the same dependence parameter.

### M.3.7 Properties (informative)

M.3.7.1 The theorems assume of each requirement: *S* ⊑ *S*′ ∧ ready(*q*, *S*) ⇒ ready(*q*, *S*′); what *q* adds is finite, is the same in every such *S*′, and states no new requirement. The nodes of a unit are then finitely many.

M.3.7.2 A state *S* is **closed** where pos(*S*) = *S*.

M.3.7.3 Closure &mdash; The state that pos reaches from *S*, applied until nothing changes, is the least closed state above *S*, and pos rejects only where there is none. Applying one conclusion of pos at a time, in any order, reaches the same state.

M.3.7.4 Proof sketch of M.3.7.3 &mdash; pos adds no pair (*q*, no), and a requirement fires whether or not such a pair is there. Each premise stays true in every state above. For ≈ only grows, and a form once given is kept. The premise on a protocol asks that *b*.0 be determined before it asks the form of *b*.0. So every conclusion reached holds in every closed state above *S*.

M.3.7.5 cl(*S*) is closed and unchanged by bare, and is below every closed state above *S* that also holds what bare adds in computing cl(*S*). It need not be the least closed state above *S*.

M.3.7.6 Proof sketch of M.3.7.5 &mdash; bare adds such equations alone, to a closed state. It has a negative premise, so a closed state can give *b*.0 a form that keeps the two apart.

M.3.7.7 Termination &mdash; a chain of states, each above the one before and different from it, has at most 2*n* + 2*r* steps where *r* ≥ 1, and at most 2*n* + 2 where *r* = 0. Here *n* is the number of nodes and *r* that of requirements. So *S*\* exists or the unit is rejected.

M.3.7.8 Proof sketch of M.3.7.7 &mdash; Each step gives a form to a class, joins two classes, or adds a pair to *F*.

M.3.7.9 Common types &mdash; Decay here omits the decay to a reference to a protocol type. Where J(*K*) is defined, it is above every member of *K* by decay and below every descriptor that is above every member; it is undefined exactly where no descriptor is above every member. Where the candidates of take have a solution up to decay, sol exists and is the least.

M.3.7.10 Proof sketch of M.3.7.9 &mdash; By cases on the tribe, the modifiers, *κ*, and *ρ*. The descriptors over the finitely many lengths and protocols are finite, so *σ*<sub>*k*</sub> rises from nothing to the least fixed point. Decay is here as far as descriptors tell; that two referents are one type is M.3.6.3.

M.3.7.11 Determinacy &mdash; let two units have the same nodes, and the same components, relations, requirements, implantations, and declarations as sets. Then they have the same verdict, solution, and types.

M.3.7.12 Proof sketch of M.3.7.11 &mdash; A state holds the pairs of the fired requirements, so every relation is a function of the state; each item is a function of the state, its additions made all at once.

M.3.7.13 Forms &mdash; no closure and no item changes a form that is given, and a written type has its written form in *S*\*.

M.3.7.14 Proof sketch of M.3.7.13 &mdash; By M.3.1.4 each step goes up, and a written form is in *S*<sub>0</sub>.

M.3.7.15 An accepted unit &mdash; equated nodes are one class; each form that the text states holds; a literal has a numeric type; each flow is assignable; each node of the text and each type within it is determined, and none contains itself; each requirement has fired; and an expression that names a binding, `const`, or `static` has its one type.

M.3.7.16 Proof sketch of M.3.7.15 &mdash; *S*\* is closed, and M.3.6 holds of it.

M.3.7.17 Names &mdash; renaming the nodes of a unit by a one-to-one map, and its requirements likewise, renames its solution. It changes neither the verdict of the unit nor its types.

M.3.7.18 Proof sketch of M.3.7.17 &mdash; No definition of M.3.3 to M.3.6 reads a node or a requirement other than by its identity.

## M.4 Reference chains

This subclause states as formulas some of the definitions and constraints of §8.1.1 to §8.1.4.

The symbols *o*, *p*, *q* stand for objects, *i* for the index of a parameter, *j*, *k*, *l*, *m* for numbers, *r*, *s* for managed references, *u*, *v*, *w* for places, *P*, *Q* for loci, *σ*, *τ* for paths, *e* for an evaluation, and *a*, *b*, *t* for names of routes. M.4.1 to M.4.3 are read within one body, a subroutine body or a translation-time expression. In M.4.1 to M.4.4 an object and its constituent objects are deemed to have the same places, and all immortal objects of reference-bearing type one object *Z*, as are the objects that one binding identifier names, or one expression produces, in different iterations; a type parameter is deemed the type that §8.1.1 states it stands for.

### M.4.1 Dependence (§8.1.1)

M.4.1.1 The **place** (*o*, *k*) is what *o* holds where *k* = 0, what is directly behind *o* where *k* = 1, and what is further behind where *k* = 2; a greater *k* is deemed 2.

M.4.1.2 For each place *u*: *H*(*u*) is the set of the references on which what is at *u* depends; *S*(*u*) is that for what is stored into *u* through a reference; and *D*(*u*) is that for what is so stored into *u* or into a place *v* with *v* ≺ *u*, directly or through other places. *u* ≺ *v* relates two places as M.4.1.3 and M.4.1.7 state.

M.4.1.3 (*q*, *l*) takes (*p*, *k*) ⇔ for each *j*: *H*(*p*, *k* + *j*) ⊆ *H*(*q*, *l* + *j*), and, where *l* + *j* ≥ 1, (*p*, *k* + *j*) ≺ (*q*, *l* + *j*).

M.4.1.4 An operand reached through *m* references after the last unmanaged one, the first of them held by *o*, is at (*o*, *m*). An operand that names *p* and is reached through no reference is at (*p*, 0). An unmanaged reference, what lies directly behind one, what `instruct` stores, and an immortal outermost object whose type is not reference-bearing, with its constituent objects, are at no place.

M.4.1.5 A reference expression that makes *r*, held by *q*, from an operand at *u*: *r* ∈ *H*(*q*, 0); *H*(*w*) ⊆ *H*(*q*, 0) for each place *w* that holds a reference on the way to the operand; and (*q*, 1) takes *u*; where *u* is (*Z*, 0), (*q*, 0) takes it too. Where the value that a literal, a constant, or a crossing yields is, or holds, a managed reference of reference-bearing referent type to an immortal object, and *q* holds that reference: (*q*, 0) and (*q*, 1) each take (*Z*, 0).

M.4.1.6 A **put** of (*p*, *k*) into (*q*, *l*) is, where *l* = 0, that (*q*, 0) takes (*p*, *k*), and, where *l* ≥ 1, the following for each *j*: *H*(*p*, *k* + *j*) ⊆ *S*(*q*, *l* + *j*), and, where *j* ≥ 1, *D*(*q*, *l* + *j*) ⊆ *S*(*p*, *k* + *j*). A load, a copy, a transfer, and a store of a value of a tracked type are each a put of the source place into the receiving place. No other load, copy, transfer, or store is a put.

M.4.1.7 *u* ≺ *v* ⇒ *S*(*v*) ⊆ *S*(*u*) ∧ *D*(*u*) ⊆ *D*(*v*). For each *u*: *S*(*u*) ⊆ *D*(*u*) ⊆ *H*(*u*).

M.4.1.8 The nine sets *H*(*Z*, *k*), *S*(*Z*, *k*), and *D*(*Z*, *k*), for *k* from 0 to 2, are equal to one another.

M.4.1.9 The sets of the places and ≺ are the least that satisfy M.4.1 and M.4.3.1 to M.4.3.3, all statements of the body taken together.

### M.4.2 Protection (§8.1.2)

M.4.2.1 A locus is (*o*, *σ*), each step of the path *σ* being a field or a dereference, an element being deemed its array.

M.4.2.2 (*o*, *σ*) overlaps (*p*, *τ*) ⇔ *o* = *p* ∧ (*σ* is a prefix of *τ* ∨ *τ* is a prefix of *σ*).

M.4.2.3 Take the references through which an operand is reached after the last unmanaged one. Where none of them is copyable, they are its way. Otherwise the way begins at a copy of the last copyable one, and the locus of the operand begins at that copy. What lies directly behind an unmanaged reference has no locus.

M.4.2.4 *r* is still used at a point ⇔ some *o* with *r* ∈ *H*(*o*, *k*) for some *k* is a holder at that point, and some trace leads there from the making of *r* along which *o* does not cease to be a holder and the destruction of the object at which the locus of *r* starts is not completed.

M.4.2.5 Let an evaluation make *r* from *P* = (*o*, *σ*), and *e* be any evaluation, that one and others of the same expression included, at whose point *r* is still used, a matching performing its transfers at the point where it ends. For no *τ*: *e* transfers from (*o*, *τ*). For no *Q* that overlaps *P*: *e* stores into *Q* and *r* is exclusive; or *e* makes a reference *s* from *Q*, that making not being the one of *r*, and *r* or *s* is exclusive.

M.4.2.6 For each *p*, each other holder *o* that is still one when *p* is destroyed, and each *k*: no reference in *H*(*o*, *k*) was made from a locus that starts at *p* and has no dereference.

### M.4.3 Invocations (§8.1.3)

M.4.3.1 An invocation has an object *α*<sub>*i*</sub> for each parameter index *i* and an object *β*. The argument for parameter *i* is copied or transferred into (*α*<sub>*i*</sub>, 0), and the result from (*β*, 0) into the place that receives it. In the invoker, *α*<sub>*i*</sub> is a holder during the invocation and is destroyed when it ends, and *β* is a holder until the result has been copied or transferred from it and is then destroyed. In the body of a subroutine, (*p*, 0), *p* being the object of parameter *i*, takes (*α*<sub>*i*</sub>, 0); what the body returns is copied or transferred into (*β*, 0); and *α*<sub>*i*</sub>, *β*, and *Z* remain holders until every object of the body, its parameters’ too, is destroyed.

M.4.3.2 In a route, parameter *i* written with *k* asterisks names (*α*<sub>*i*</sub>, *k*), `return` with *k* asterisks names (*β*, *k*), and `static` names (*Z*, 0). With `...` after the asterisks it names that and each greater *k*.

M.4.3.3 For each route, each name (*o*, *k*) of each of its sources, and each name (*q*, *l*) of its target: the invocation puts (*o*, *j*) into (*q*, *l*) for each *j* from *k* to 2. An invocation makes these puts and no other dependence in its invoker.

M.4.3.4 A **marker** is a reference that only this item puts into a set. For the body of a subroutine, M.4.1 is solved twice: for the body, giving the **body solution**, and for the puts of M.4.3.3 for the routes of the signature on *α*<sub>*i*</sub>, *β*, and *Z* in place of the body, giving the **route solution**. In both, each of *H*, *S*, and *D* of each place of each *α*<sub>*i*</sub>, of *β*, and of *Z* contains a marker of its own. Each marker that is in one of these sets in the body solution is in that set in the route solution.

### M.4.4 Signatures (§8.1.4)

M.4.4.1 A signature with no `routes` clause whose result type is tracked has one route, whose sources name (*α*<sub>*i*</sub>, *k*) for each *i* and each *k* and whose target names (*β*, 0).

M.4.4.2 For a signature and a name *t*, let *G*(*t*) be the set of the names *a* such that some route has *a* among the names of its sources and *t* among the names of its target (M.4.3.2). Two signatures have the same routes ⇔ *G*(*t*) is the same for both, for each *t*, where both are substituted and each that M.4.4.1 gives a route is then given it.

### M.4.5 Properties of the constraints (informative)

M.4.5.1 An access **goes by** the outermost object (§2.2.4) of the object accessed where made through no reference, by what the last reference goes by where through managed ones, and by nothing through an unmanaged one. A managed reference goes by what the access to its operand goes by or, having no operand, by its referent.

M.4.5.2 Reading a reference to reach what it designates is a load of it. A load that goes by something yields the reference in its place where the last write there was by a store that placed it and went by the same. Every other load yields a new one; where it is exclusive, that load places it there.

M.4.5.3 A managed reference is **checked** where a literal, a constant, or a reference expression other than a reinterpretation makes it, its operand not lying directly behind an unmanaged reference. A copy or a transfer that the programme determines (§2.1) yields the reference that it takes. Every other managed reference is **unchecked**, goes by itself, and is made from no other.

M.4.5.4 A use of a reference is a load of it or an access through it. It is **wanted** from its making until the last use of it or of one made from it. Two objects **overlap** where one is the other or a constituent object (§2.2.4) of it, or their storage regions have a common cell. An object **rests on** a reserved object where it is that object, or its storage region is a non-empty part of that object’s and its type neither is nor has as a constituent a managed reference type.

M.4.5.5 An execution is **vouched for** where:

&mdash; the referent of each unchecked reference rests, when the reference is made, on a reserved object whose object lifetime does not end while the reference is wanted. Where that reference is exclusive, each access meanwhile to an object that overlaps the referent is performed through a reference;

&mdash; no two managed references wanted at one time have overlapping referents where neither is made from the other, one of them is unchecked, one is exclusive, and the other is **writable**, permitting stores or having a referent with a constituent object that is a field with field mutability;

&mdash; each store that goes by no object writes into no object whose object lifetime has ended, writes a managed reference only to a reserved object of its type, writes nothing else over one, and changes no discriminant of a variant that can hold one.

M.4.5.6 In these theorems an execution is what one execution context performs in an execution of a conforming programme, and an object lifetime ends where it ends in that execution. Storage that no rule of this specification ever reserves is deemed reserved, throughout, for outermost objects of disjoint storage regions, whose object lifetimes do not end. The theorems hold of every such choice of objects.

M.4.5.7 Safety &mdash; Take the longest initial part of an execution, in its programme order, in which:

&mdash; the context performs what the programme determines (§2.1) and what §2.5 adds, and nothing else;

&mdash; each invocation through a subroutine pointer reaches a subroutine of its type, no capacity limit of the environment is exceeded, and no two outermost objects whose storage is reserved at one time have a cell in common;

&mdash; each load of a managed reference, or of a discriminant of a variant that can hold one, is from an initialized object and reads at each cell what the last write to that cell in that part, or else its initial write (§2.2.1), placed there.

Where that part, taken as a whole execution, is vouched for, no access in it goes through a managed reference after the end of the object lifetime of a reserved object on which its referent rested when the reference was made; and each store or transfer in it that overlaps the referent of an exclusive reference then wanted goes through that reference, through one made from it, or through an unmanaged one.

M.4.5.8 Invocations &mdash; Replace each invocation that has a body by that body, with new parameter objects, unless it reaches a subroutine that invokes itself. The result satisfies M.4.2, and each body so unfolded makes no dependence, among what its invoker sees, beyond its signature’s routes.

M.4.5.9 Proof sketch of M.4.5.7 &mdash; Invocations, recursive ones too, are replaced by bodies as deep as the execution goes; M.4.5.10 holds at any depth. An instance of a generic body transfers what the body transfers (§8.7) and satisfies M.4.2 and M.4.3.4 where the body does.

&mdash; Records. Where a store that goes by an object places a checked reference *r*, the sets of that object, an array’s covering its elements, contain *r* and all that *r* is made from, and what lies behind *r* is recorded behind that object; for a store that goes by an unchecked reference, behind the object holding that one. This holds where *r* is made (M.4.1.5), and puts keep it (M.4.1.6, M.4.1.9); *S* and *D* carry a store by reference to all that the reference is made from. A load after another write there, or by something else, yields an unchecked reference (M.4.5.2).

&mdash; Use. The next use of a wanted checked reference, or of one made from it, reaches it from an object that holds it or has it behind, so that object is a holder until then (M.4.2.4). In a loop that use can precede the making in the text; a trace leads there from the making (M.4.2.4). Once the object at which the locus of a reference starts is destroyed, nothing reaches the referent by that locus, and of the references it is made from, the one made by name is still used.

&mdash; Going back. From a reference go to the last reference on the way to its operand, and so on, to a reference made by name (a literal or constant is deemed to make one so) or unchecked. The referent of this end contains the referents of all that were passed. All passed from an exclusive reference are exclusive, no `$` being reached through a shared reference: §8.1 has no such referent, and a generic body reaches nothing within a value of a type parameter. All passed from a writable one are writable. M.4.2.5 refuses each disturbance named below. One induction over the execution shows the next two claims: the first uses the second at earlier moments, the second the first up to its own.

&mdash; One locus. M.4.2.5 compares loci, and two loci can name one cell. Let a wanted reference *a*, exclusive or writable, have an exclusive reference *z* anywhere on its way. Then whatever, while *a* is wanted, makes such a reference through *z*, stores through *z*, or transfers *z*, by itself or within a value, reaches *z* by the locus by which *a* did. So *z* does not move meanwhile, since the transfer would start at the object at which the locus of *a* starts. Suppose the two loci differ. At least one then goes through references, two names of one object and path being one locus, and going back from the last of these ends at a reference whose referent contains *z*. If the other locus is a name, an unchecked end cannot yield the same *z* as the name (M.4.5.2), and an end made by name is exclusive and overlaps that name, so one disturbs the other. If both go through references, their last ones are exclusive, no `$` being reached through a shared reference, and both hold *z* in their referents. So one is made from the other, by the next claim. If they are one, ask the same of it along shorter ways. Otherwise let *y* be the one from which the other, *y*′, is made. By this claim on shorter ways or earlier, the reference made through *y* toward *y*′ found *y* by the same locus as the way that ends at *y*. Those two loci overlap, both referents holding *z*, and again one disturbs the other.

&mdash; Overlap. Let two references wanted at one moment overlap, one of them exclusive, and let either the other be writable or both lie on ways to one reference. Then one is made from the other. Suppose not, and go back from each. If the two come to a common reference, take the first, *z*, which is exclusive. The two references passed just before *z* found it by one locus (first claim), and their referents overlap, so making the later one disturbed the earlier. If they never meet, their ends overlap: ends made by name disturb one another likewise, and an unchecked end is excluded by M.4.5.5 where the other is writable, and, on ways to one reference, by M.4.5.2, since both ways must go by one thing.

&mdash; Stores. Let a store or a transfer overlap the referent of a wanted exclusive reference *s*, and go through neither *s*, one made from it, nor an unmanaged one. Made by name, it disturbs the reference at which going back from *s* ends, or M.4.5.5 excludes it, where that one is unchecked. Made through a reference *q*, it has *s* made from *q*, by Overlap, and *q* stays where it is until the store (§8.1.2). The reference made through *q* toward *s* found *q* by the locus by which the store does, and their loci overlap, so the store disturbs it.

&mdash; Ended objects. Let a reference be used after the end of a reserved object *p* on which its referent rested, and take the first such use of it or of one made from it. Going back from it ends at an unchecked one, which M.4.5.5 excludes, or at one made by name from *p*’s outermost object, to which it is tethered. Nothing has used it since *p* ended, so the object from which this use reaches it was a holder of it when *p* was destroyed. M.4.2.6 refuses that.

&mdash; No step looks past its starting use, so the initial part suffices.

&mdash; The sketch passes over temporaries and returning results, holders like others, and destructors, invocations like others.

M.4.5.10 Proof sketch of M.4.5.8 &mdash; Proceed by induction on the depth of replacement. Where none is replaced, each body satisfies M.4.2 and M.4.3.4, the programme being conforming, and at each further depth each body put in place satisfies both by induction, so the invoker with that body in it remains.

&mdash; A put moves a set whatever is in it (M.4.1.6), so the markers of M.4.3.4 stand for whatever any invoker has at those places, and the invoker’s sets gain nothing that the invocation did not give them.

&mdash; Two parameters can reach one object of the invoker, which the body judged alone keeps apart. No reference is still used longer for that: *α*<sub>*i*</sub>, *β*, and *Z* are holders until the objects of the body are destroyed (M.4.3.1), so what the invoker sees was already still used for as long as the object at which its locus starts lasts, and tethered to none of the objects of the body.

&mdash; The body and the invoker can name one cell by different loci. A locus of the one and a locus of the other start at one object only where that object is immortal. No exclusive reference is made from a locus that starts there (§8.1, §8.1.2), and nothing is transferred out of it. So neither disturbs the references of the other.
