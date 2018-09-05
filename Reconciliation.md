[SOURCES]
- https://reactjs.org/docs/reconciliation.html

This article explains the choices made in React’s “diffing” algorithm so that component updates are predictable while being fast enough for high-performance apps.

1. When diffing two trees, React first compares the two root elements. Than reconciliation alg. goes deeper into tree.
2. When it meets element/node of different type (ex. <img> instead of <div>), React will tear down the old tree and build the new tree from scratch. Full rebuild. 
When tearing down a tree, old DOM nodes are destroyed. Component instances receive `componentWillUnmount()` When building up a new tree, new DOM nodes are inserted into the DOM. Component instances receive `componentWillMount() `and then `componentDidMount()`. Any state associated with the old tree is lost.
3. When element/node is of same type, than React looks at the attributes/properties of both, keeps the same underlying DOM node, and only updates the changed attributes.

### Keys

React supports a key attribute. When children have keys, React uses the key to match children in the original tree with children in the subsequent tree. For example, adding a key to our inefficient example above can make the tree conversion efficient:

