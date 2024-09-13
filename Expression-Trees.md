## Overview

**Expression Trees** are a specific type of tree data structure where each node represents an operator or operand of a mathematical expression. These trees are used to evaluate or transform expressions, such as converting between infix, prefix, or postfix notation.

**Key Concepts of Expression Trees:**

1. **Internal Nodes**: Represent operators (e.g., `+`, `-`, `*`, `/`)
2. **Leaf Nodes**: Represent operands (e.g., numbers or variables)
3. **Hierarchy**: The structure of the tree determines the order in which the expression is evaluated based on operator precedence

## Types of Expressions:

* **Infix Expression**: Operators are placed between operands. For example:` a + (b * c)`
* **Prefix Expression**: Operators are placed before operands. For example:` + a * b c`
* **Postfix Expression**: Operators are placed after operands. For example:` a b c * +`

## How Expression Trees Work:

**Example**:

Consider the infix expression: `a + b * c`

1. **Expression Tree Structure**:
* The root node is + because addition is the last operation performed
* The left child of + is a
* The right child of + is the result of the multiplication b * c
* The tree looks like this:

```css

      +
     / \
    a   *
       / \
      b   c
```
2. **Traversals in Expression Trees**:

* **Infix Traversal**: Recreate the expression by visiting the left subtree, the current node, and the right subtree. This gives: `a + (b * c)`
* **Prefix Traversal**: Visit the root, then the left subtree, and finally the right subtree. This gives: `+ a * b c`
* **Postfix Traversal**: Visit the left subtree, the right subtree, and then the root. This gives: `a b c * +`

## Evaluating Expression Trees:

Expression trees can be used to evaluate mathematical expressions systematically. By traversing the tree in a particular order, we can calculate the result of an expression.

For example, to evaluate the expression tree for `a + b * c`:

* Perform the multiplication first (`b * c`).
* Then, add the result to **a**.

## Use Cases of Expression Trees:

1. **Compiler Design**: Expression trees are commonly used in compilers to represent expressions in abstract syntax trees (ASTs) and generate machine code.
2. **Expression Evaluation**: They are useful for evaluating mathematical expressions or generating expressions in different notations (infix, prefix, postfix).
3. **Optimizing Expressions**: Expression trees allow easy manipulation and optimization of mathematical expressions by rearranging or simplifying nodes.

**Summary**:

Expression trees provide a structured way to represent and evaluate mathematical expressions. Each node holds an operand or operator, and the structure of the tree reflects the precedence and association of operations. Traversing these trees in different ways yields different forms of the expression (infix, prefix, postfix), and they can be used for efficient evaluation and transformation of complex expressions.

### Examples

* [With BaseTreeNode](https://github.com/astrapi69/gen-tree/wiki/Examples#example-using-expression-tree-with-basetreenode) An example with BaseTreeNode from [gen-tree](https://github.com/astrapi69/gen-tree) repository that implements ITree