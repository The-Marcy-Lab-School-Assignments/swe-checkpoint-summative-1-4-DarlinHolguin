# Short Response Questions

Answer each question completely but concisely. Use proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or MDN, but do NOT copy and paste definitions verbatim — write answers in your own words.

You can earn up to **6 points per question** (3 points for technical content, 3 points for writing quality).

Before submitting, use a spell checker to ensure your responses are free of grammar and spelling errors.

---

### Question 1: Scope

The following code throws a `ReferenceError` at runtime. Explain **why** this error occurs. Your answer must use the word **scope**.

```js
const calculateFinalPrice = (price, hasCoupon) => {
  const taxMultiplier = 1.1;
  if (hasCoupon) {
    let finalPrice = (price - 5) * taxMultiplier;
  } else {
    let finalPrice = price * taxMultiplier;
  }
  return finalPrice;
};

calculateFinalPrice(50, true);
```

**Your Answer:**
The reason why the given code throws a `ReferenceError` at runtime is because of `finalPrice` being declared within the `if/else` blocks using `let` and then being returned outside both blocks. This error occurs because when JS runs code and reaches the `return finalPrice` it gives `ReferenceError` because the declarations of `finalPrice` were made in the **block scope** and in Javascript's eyes `finalPrice` doesn't exist.

### Question 2: Encapsulation and Private Fields

Explain what **encapsulation** means in object-oriented programming. What does the `#` syntax do in a JavaScript class, and why is it useful?

**Your Answer:** What **Encapsulation** in object-oriented programming means is the bundling of the inside of an object's data together as well as the methods that operate on that data into just one object. Meaning that the only way to modify this data would be through the object's methods and blocks off anything that may want to reach in and modify the data directly.

The `#` syntax in Javascript class allows for the marking of a field or method to be made private solely to the class that it is defined in. The reason why this is useful is because it can prevent data from becoming broken, or being mutated when it's not supposed to. Essentially making it so that the only way to add or read it, is through the class's own methods.

### Question 3: Flexbox vs. CSS Grid

Explain the difference between **Flexbox** and **CSS Grid** and provide an example of a component of a website that would use each.

**Your Answer:** The difference between **Flexbox** and **CSS Grid** is that Flexbox is one dimensional. When it is set it arranges items across a singular axis in either a row or a column. CSS Grid is two-dimensional meaning that it lets you define both the rows and the columns at the same time.

An example of a component of a website that each would use is for Flexbox say there is a navigational bar with a logo on the left side and links on the right side, Flexbox would excel in this because the items in this navigational bar would be aligned across the axis in one row. CSS Grid is more fit for instances where a collection of items are shown, here it would excel because it would structure the layout in both axis where multiple rows and columns of cards need to be lined up in both directions.

---

### Question 4: Async Execution Order

In what order will the numbers be logged when this code runs? List them and explain why they appear in that order.

```js
console.log("1");

const loadRecipe = async (id) => {
  console.log("2");
  const response = await fetch(`https://dummyjson.com/recipes/${id}`);
  const data = await response.json();
  console.log("3");
  return data;
};

loadRecipe(1);
console.log("4");
```

**Your Answer:**

---
