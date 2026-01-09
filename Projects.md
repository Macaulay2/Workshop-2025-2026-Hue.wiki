Group leaders can edit this wiki page to provide a description and background for their projects.

# Multigraded Hilbert functions and regularity


***


# Adventures in small dimension rings


***


# Regularity-3 Edge Ideals

(Group members: Hailong Dao, Tim Duff, Nguyễn Thu Trang, Jaewoo Jung, Đặng Thị Kiều Uyên, Le Na)

This project was concerned with the following invariant of a finite, undirected graph $G$ with no isolated vertices: $`\alpha (G) = \displaystyle\frac{\# E (G)}{\tau (G)^2}.`$

Here, $` \tau (G) `$ is the minimum vertex cover number of $G$. In terms of the edge ideal $`I_G`$ and its Alexander dual $`J_G`$,

$$\alpha (G) = \displaystyle\frac{\deg (J_G)}{(i_1 (G))^{\text{codim} (J_G)}} $$, 

where $`i_1 (G)`$ denotes the smallest degree of any minimal generator of $`J_G`$.
We are interested in the graphs which extremize $\alpha (G)$ subject to the constraint that the Castelnuovo-Mumford regularity of $I_G$ is fixed. The case where $I_G$ has regularity $2$ is solved by celebrated theorem of Fröberg. Our experiments conducted this week led to conjectural descriptions of the minimizing and maximizing graphs in the next interesting case, where $I_G$ has regularity $3.$

[See here for an initial version of the "GraphRegularity" package developed during this workshop.](https://github.com/Macaulay2/Workshop-2025-2026-Hue/tree/main/GraphRegularity)

***


# Weierstrass points and semigroups 

Group:
Biplab Dawn
David Eisenbud (Leader)
Sarah El Boustany
Olga Garkusha
Saeeda Isidro
Parian Kherzerlov
Hoang Hujen Trang

We studied numerical semigroups, with the goal of finding more semigroups
that are NOT Weierstrass semigroups by the new criterion of Eisenbud and Schreyer,
in that they are "degree-special". These are 4-generator semigroups whose
semigroup ideal has a graded free resolution of a very special form,
which is tested by code in the package "AIWeierstrass" written by Eisenbud and Schreyer.

First we spent some time making experiments using M2, and found several new examples, including
several new sequences generalizing the one found by Eisenbud and Schreyer, which fill in
some of the gaps in the list of previously known genera of degree-special semigroups.

Then we turned to more theory, and discussed the Kunz cone of semigroups. Using the
Polyhedra package we were able to compute families of semigroups of given genus, and
the same techniques will enable the computation of such families restricted to lie
on a given face of the Kunz cone.





***




# Labelled chain complexes




***

***




# Labelled chain complexes




***



# Equivariant Betti tables for varieties of binary forms

Group:
Michael Perlman,
Ethan Reed (Leader)

This project is concerned with varieties of reducible binary forms. Such varieties are equivariant with respect to the special linear group SL_2. This group will write code to investigate the equivariant Betti table of these varieties, and store the data in a database for future researchers.


