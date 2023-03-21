```
 _______________________________
|                               |
|          AppComponent         |
|_______________________________|
| 📝 |                           |
|----|  Description:            |
| 📚 |  This is the description  |
|----|  of the appComponent. It  |
| 🧪 |  provides information on  |
|----|  its purpose and usage.   |
| 💻 |                           |
|----|___________________________|
```



1. **Create the AppComponent component**: Create a new React component called `AppComponent` that will display the information you want, such as the name, description, and files:

   ```
   import React from 'react';

   const AppComponent = ({ node }) => {
     return (
       <div>
         <h3>{node.title}</h3>
         <p>{node.description}</p>
         {node.files.map((file, index) => (
           <div key={index}>
             <span>{file.name}</span>
           </div>
         ))}
       </div>
     );
   };

   export default AppComponent;
   ```

2. **Create a custom node type**: Define a custom node type for the `AppComponent`:

   ```
   import AppComponent from './AppComponent';

   const appComponentType = 'appComponent';

   const nodeTypes = {
     [appComponentType]: {
       typeText: 'AppComponent',
       shapeId: '#appComponent',
       render: (node) => <AppComponent node={node} />,
     },
   };
   ```

   Here, the `render` property of the custom node type is a function that receives the node data and returns the `AppComponent` React component with the required props.

3. **Update the graph data**: Add a new node with the custom type to the graph data:

   ```
   const graph = {
     nodes: [
       {
         id: '1',
         type: appComponentType,
         title: 'Node 1',
         description: 'Description of Node 1',
         files: [
           { name: 'File 1' },
           { name: 'File 2' },
           { name: 'File 3' },
           { name: 'File 4' },
         ],
         x: 0,
         y: 0,
       },
       // Other nodes...
     ],
     edges: [
       // Your edges...
     ],
   };
   ```

4. **Add the custom node type to the Graph component**: Pass the updated `nodeTypes` object to the `Graph` component:

   ```
   <Graph
     nodeKey={NODE_KEY}
     nodes={graph.nodes}
     edges={graph.edges}
     nodeTypes={nodeTypes}
     edgeTypes={edgeTypes}
     // Other props...
   />
   ```

Now, the `Graph` component should render the custom `AppComponent` React component for nodes with the `appComponent` type.
