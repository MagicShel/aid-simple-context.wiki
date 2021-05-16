#### Why Aspects?
Aspects were the last feature that the original creator of Simple Context 2 (OnePunchVAM) pushed before leaving the project. Aspects are meant to replace the complicated Titles feature and the limited Relations feature and designed to expand upon both while being much easier to understand, create, and use.

#### Creating and Using Aspects
Aspects are located on the second page of an entry and can be accessed in two different ways:
1) You can pull up an existing entry with `/e Bob` and then move to the second page with `>>`
2) You can simply type `/a Bob` and it will pull up the second page of Bob's entry, which is the Aspects page

Creating aspects is the same as creating notes. Type `+` followed by the desired label for the new aspect, followed by `:` and the content of the aspect. For example, if we have an entry labeled Mario and give it an aspect like so:

<sub>An example aspect</sub>
```
+Brother: Luigi
```

Then whenever Mario's entry is placed into the context, this bit of information about Mario having a brother named Luigi will be injected along with it, whenever relevant.

*Wait a minute, that sounds exactly like a note. What's the deal?*

#### Notes vs Aspects
Aspects are actually quite similar to notes but with two important differences:
1) Aspects are not injected into the context exactly as written but instead appear together as a single line of condensed JSON data.
2) Notes are prioritized over aspects such that the positioning of an entry's aspects in the context follows directly behind one or more of the entry's notes. More on this later.

All of this effectively makes aspects better suited for organized information such as itemized lists of entities, connections, or facts whereas notes remain the best choice for descriptions and flavor text.

Take for instance these two pieces of information:

<sub>Two pieces of information about Mario</sub>
```
Mario remembers when Princess Peach was first abducted in 1985.

Mario is a 40 year old Italian plumber who wears blue overalls and has two brothers, Luigi and Wario.
```

This information could be represented in a number of ways, but for our purposes let's examine how they might look in the LMI both as notes and as aspects.

<details>
<summary>As notes...</summary>

<sub>The two pieces of information as seen on the Mario entry's Notes page</sub>
```
📑+main: Mario is a 40 year old Italian plumber
👁️+seen: Mario wears blue overalls
🔉+heard: Mario has an Italian accent
💬+topic: Mario remembers when Princess Peach was first abducted in 1985
topic+brothers: Mario has two brothers, Luigi and Wario
```

(and assuming `SEEN`, `HEARD`, and `TOPIC` triggers have been activated simultaneously)

<sub>The two pieces of information as seen in the LMI as notes</sub>
```
<< Mario has two brothers, Luigi and Wario>>>>
<< Mario remembers when Princess Peach was first abducted in 1985>>>>
<< Mario wears blue overalls>>>>
<< Mario has an Italian accent>>>>
<< Mario is a 40 year old Italian plumber>>>>
```

</details>

<details>
<summary>As aspects...</summary>

<sub>The two pieces of information as seen on the Mario entry's Aspects page</sub>
```
+Age: 40
+Ethnicity: Italian
+Job: Plumber
+Wears: Blue Overalls
+Brother: Luigi, Wario
+Remembers: Princess Peach was first abducted in 1985
```

<sub>The two pieces of information as seen in the LMI as aspects</sub>
```json
{" Mario":{" Age":" 40"," Ethnicity":" Italian"," Job":" Plumber"," Wears":" Blue Overalls"," Brothers":[" Luigi"," Wario"]," Remembers":" Princess Peach was first abducted in 1985"}}
```
<sub>Note that the single space before each name/label are intentionally added by SC2 on injection in order to better tokenize each word.</sub>

</details>

As you can see, the first piece of information `Mario was the royal plumber back before Princess Peach was first abducted in 1985` is easier to represent through one or more notes since it is a more descriptive and complex piece of background information which doesn't translate as well through something like a set of character traits.

However, the second piece of information `Mario is a 40 year old Italian man and wears blue overalls` is fairly important basic information which, if represented via notes, takes up a lot of screen space, wastes a lot of tokens ("is", "a", "and", etc), and would need to be split across several different notes which, depending on how recently they were triggered, might be too far back in the context to be consistently used by the AI.

Thus the best approach when building an entry is to consider the purpose and desired placement of its information within the context. Is the information more basic than descriptive? Then it should probably be an aspect unless it cannot be articulated effectively via an itemized list, in which case it belongs either in `📑+main` or as an additional note. Is the information more situational? Then it might be better as a `SEEN`/`HEARD`/`TOPIC` style note unless it comes up often enough such as with an entry's `+Equipment: Sword, Iron Breastplate, Silver Greaves`, etc.

At the end of the day, it doesn't really matter which you choose but rather what makes your story work for you. There's no harm in simply thinking of aspects as an extension of the `📑+main` note or as merely a replacement for the old Relations page.

That said, if used well, aspects can be quite powerful in their own right.

#### Advanced Use of Aspects
(UNDER CONSTRUCTION)

##### Aspects as Titles




##### Aspects as Relations



##### Aspects as Races, Inventory, Secrets, etc


