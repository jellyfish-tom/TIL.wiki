[SOURCES]
- https://reactjs.org/docs/reconciliation.html
- https://www.codecademy.com/articles/react-virtual-dom

Once the virtual DOM has updated, then React compares the virtual DOM with a virtual DOM snapshot that was taken right before the update.

In summary, here's what happens when you try to update the DOM in React:

1. The entire virtual DOM gets updated.
2. The virtual DOM gets compared to what it looked like before you updated it. React figures out which objects have changed.
3. The changed objects, and the changed objects only, get updated on the real DOM.
4. Changes on the real DOM cause the screen to change.

How React “diffing” (Reconciliation) algorithm works:

1. When diffing two trees, React first compares the two root elements. Than reconciliation alg. goes deeper into tree.
2. When it meets element/node of different type (ex. <img> instead of <div>), React will tear down the old tree and build the new tree from scratch. Full rebuild. 
When tearing down a tree, old DOM nodes are destroyed. Component instances receive `componentWillUnmount()` When building up a new tree, new DOM nodes are inserted into the DOM. Component instances receive `componentWillMount() `and then `componentDidMount()`. Any state associated with the old tree is lost.
3. When element/node is of same type, than React looks at the attributes/properties of both, keeps the same underlying DOM node, and only updates the changed attributes.

### Keys

React supports a key attribute. When children have keys, React uses the key to match children in the original tree with children in the subsequent tree. For example, adding a key to our inefficient example above can make the tree conversion efficient:

