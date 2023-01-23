## Representing Formulas as Blocks
Welcome to the sheet block editor. This page demonstrates the main concepts of the editor. It's key feature is a block based representation of Google Sheet formulas. These blocks can be connected, composed, and edited to make formulas.

<p style="text-align:center">
<img width="663" alt="blocks representing the formula '=AND(E3 >= WEEKNUM(C4, ), E3 <= WEEKNUM(D4, ))'" src="https://user-images.githubusercontent.com/5686806/214142022-34e73ccb-1b5e-4d51-9bff-3d979b629614.png">
<br/>
<em>blocks representing the formula <code>=AND(E3 >= WEEKNUM(C4, ), E3 <= WEEKNUM(D4, ))</code></em>
</p>

Every formula begins with the special formula block. There is always exactly one formula block which can't be duplicated or deleted. Blocks that are unattached to the formula block are not affected by formula related operations. This can be handy for scratch work.

<p style="text-align:center">
<img width="93" alt="formula block" src="https://user-images.githubusercontent.com/5686806/214124355-7853a674-15d5-46f6-bed9-2d4c04ab8686.png">
<br/>
<em>the formula block</em>
</p>

Any block besides the formula block can be deleted by dragging it over the toolbar on the left hand side or through the right click menu.

## Text to Blocks
The editor can convert text formulas to blocks automatically. Type a formula in the formula bar and hit <kbd>Enter</kbd> or click "To Blocks" to translate into blocks. The new formula will replace any blocks attached to the formula block but any attached blocks will remain.

<p style="text-align:center">
<img alt="an animated demo of entering formula text" src="https://user-images.githubusercontent.com/5686806/214138358-0f25b20f-ea96-43c9-99e7-671333a8bd59.gif">
<br/>
<em>Entering formula text</em>
</p>


## Blocks to Text
The editor can also convert the block representation of a formula back into text. Any blocks attached to formula block will be converted into formula text automatically. This will overwrite whatever text is already there.

<p style="text-align:center">
<img alt="an animated demo of changing the formula via blocks" src="https://user-images.githubusercontent.com/5686806/214138612-5c922465-b6df-4d23-871f-739c9613cf0d.gif">
<br/>
<em>Entering formula via blocks</em>
</p>


## Finding Blocks
Blocks can be found through the categories in the toolbox or by typing in the search box.

<p>
<img alt="an animated demonstration of searching for blocks" src="https://user-images.githubusercontent.com/5686806/214136705-416a9b53-d096-44dc-a3e2-0f936c989e89.gif">
<br/>
<em>Finding blocks through search</em>
</p>

## Mutators and Variable Length Functions
Not all functions accept a fixed number of arguments but can expand to accept as many arguments as needed. This is usually shown as "..." in the help text. Similarly, array literals can take any number of arguments. Both of these cases are handled in the sheet block editor by mutating blocks.

<p>
<img width="628" alt="two MAX blocks with mutators open, showing a different number of arguments" src="https://user-images.githubusercontent.com/5686806/214122660-f1c6af64-018a-4333-8e09-655a6b848699.png">
<br/>
<em>two MAX blocks with mutators open, showing a different number of arguments</em>
</p>

Blocks that can be mutated have a gear icon. Clicking the gear opens the mutator window. Inside the window are mutator blocks that represent the state of block being mutated. Manipulating these blocks will change the shape of the mutated block. The mutator window can also be moved around by grasping the edge or closed by clicking the gear again.

For example, a MAX function block has two mutator blocks, "Item" and "variadic formula". The number of "Item" blocks inside the "variadic formula" block determines how many arguments the MAX function block has. Adding "Item" blocks will create create more arguments slots. Removing "Item" blocks will take away argument slots. All function blocks that accept a variable number of arguments work similarly.

<p>
<img alt="an animated demonstration of mutating a block" src="https://user-images.githubusercontent.com/5686806/214136310-c2fc81b9-4f30-4305-aabc-791819006d9b.gif">
<br/>
<em>Mutating a block</em>
</p>

## Help Text
Help is text can be found in the hover text wherever available.
<p>
<img width="363" alt="hover help text of the WEEKNUM block" src="https://user-images.githubusercontent.com/5686806/214141579-86192b9f-1d38-49ab-8f6e-83fde4d9f07b.png">
<br/>
<em>hover help text of the WEEKNUM block</em>
</p>


## Math output
A math style output can also be seen by hovering over the "𝝨" symbol.

<p>
<img width="729" alt="quadratic formula represented as blocks" src="https://user-images.githubusercontent.com/5686806/214123812-c0529122-9cd3-41b4-92c3-b53e2a175898.png">
<br/>
<em>The quadratic formula</em>
</p>

[comment]: <> (TODO Array Literals, Trash and Recovering from Trash)