FGLS pending work
-----------------

- [ ] Show that the full monad is FAFO
    + Implies that the finitary submonad is FAFO
- [ ] Create an algorithm for deciding equality between first-order finitary computations
    + Using the FAFO result above we have decidability of contextual equivalence for first order terms.
- [ ] Show that finitary FGLS monad preserve sifted colimits and reflexive colimits
- [ ] Check the finitely partition trees: how can we merge these to the finitary FGLS setting
- Paper related criticisms:
    + [ ] Change from intro to lambdaref is too abrupt (lambdaref should not be introduced in the overview, perhaps only later on if needed).
    + [ ] FGLS monad description is too technical
    - [ ] Sec 3 (Templates) needs better introduction: reference to overview; why are we introducing them

To be expanded
--------------

- [ ] Expand on the finitary FGLS motivation for effect dependent optimisations  
    + Consider the monad transformer given by P⊗ FGLS (tensor of theories) where P is a theory with presentation
        (morally makes the operations of the two theories commute)
    + Show commutativity of effectfull operations by considering the monad transformer
