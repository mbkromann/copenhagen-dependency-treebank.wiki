## Possessives ##

Possessive pronouns are analyzed like determiners, except that the dependency between the possessive pronoun and its noun complement is labeled "possd" (=possessed) rather than "nobj". Possessives can also be formed by combining two noun phrases with the clitic possessive marker "s", which takes a "possr" (=possessor) noun phrase complement to its left, and a "possd" noun complement to its right. Unfortunately, in the PAROLE corpus, the clitic "s" is not tagged as a separate entity, but is glued on to the last word in the possessor phrase. We therefore have to encode our analysis as a dependency graph where the clitic-marked possessor noun phrase is the head, and the possessed noun phrase is a "possd" complement of the possessor:


&nbsp;&nbsp; ![poss-01.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-01.png) 
&nbsp;&nbsp; ![poss-02b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-02b.png) 
&nbsp;&nbsp; ![poss-03b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-03b.png)

Thus, in the second graph above, "et barns" (headed by "et") acts like a possessive pronoun, so "et" takes "far" as its "possd"-complement. Similarly, in the second graph, "min klassekammerats", "min klassekammerats mors", and "min klassekammerats mors chefs" (all headed by "min") all act like possessive pronouns that take their following noun as their "possd" complement. The final "possd" complement is optional, as shown in the predicative below:


&nbsp;&nbsp; ![poss-04b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-04b.png)

In Discontinuous Grammar and treebanks that encode morphological structure, the possessive "s" should be analyzed as a separate lexeme. This gives the following more intuitive analyses, where the clitic possessive "s" has been detached from the last word in its possessor phrase:


&nbsp;&nbsp; ![poss-02.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-02.png) 
&nbsp;&nbsp; ![poss-03.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-03.png) 
&nbsp;&nbsp; ![poss-04.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/poss-04.png)

**Special possesives**[[BR](BR.md)] Some possesives are not so clearly possesive as the examples above. We have decided to analyse them as possesives, even if they have some characteristics of being modifying phrases instead. Here are some examples:


&nbsp;&nbsp; ![stine63a.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine63a.png) 
&nbsp;&nbsp; ![stine64a.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine64a.png) 
&nbsp;&nbsp; ![stine65a.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine65a.png)

> The alternative modifier-analysis would look like this:


&nbsp;&nbsp; ![stine63b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine63b.png) 
&nbsp;&nbsp; ![stine64b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine64b.png) 
&nbsp;&nbsp; ![stine65b.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine65b.png)

**Possesive or "fuge-s"?**[[BR](BR.md)] These examples could look like possesives, but they really are not. We analyse them as modifiers, and in fact they should be written and understood as one word, making it clear that the s is a "fuge-s": "en treværelses lejlighed" should be written "en treværelseslejlighed" according to the rules for danish orthography. Here are som examples of analysis:


&nbsp;&nbsp; ![stine66.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine66.png) 
&nbsp;&nbsp; ![stine67.png](https://github.com/mbkromann/copenhagen-dependency-treebank/blob/master/figs/stine67.png)


#### See also ####

