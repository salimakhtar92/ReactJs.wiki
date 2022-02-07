Create JSON file like ```mock-data.jsons```
```
{
  "name": "root",
  "isFolder": true,
  "items": [
    {
      "name": "src",
      "isFolder": true,
      "items": [
        {
          "name": "components",
          "isFolder": true,
          "items": [
            {
              "name": "comp1",
              "isFolder": false
            },
            {
              "name": "comp2",
              "isFolder": false
            }
          ]
        },
        {
          "name": "containers",
          "isFolder": false
        },
        {
          "name": "services",
          "isFolder": false
        }
      ]
    },
    {
      "name": "public",
      "isFolder": false
    }
  ]
}

```
Create ```folder.js``` file
```
import React, { useState } from "react";

export default function Folder({ mockData }) {
  console.log(mockData);
  const [expand, setExpand] = useState(false);
  if (mockData.isFolder) {
    return (
      <div className="App">
        <h4 onClick={() => setExpand(!expand)}>{mockData.name}</h4>
        <div
          style={{ display: expand ? "block" : "none", paddingLeft: "20px" }}
        >
          {mockData.items &&
            mockData.items.map((item) => <Folder mockData={item} />)}
        </div>
      </div>
    );
  } else {
    return <h4>{mockData.name}</h4>;
  }
}
```
Now in ```index.js``` file import ```Folder``` and ```JSON``` file
```
import { StrictMode } from "react";
import ReactDOM from "react-dom";
import mockData from "./mock-data.json";
import Folder from "./folder";

const rootElement = document.getElementById("root");
ReactDOM.render(
  <StrictMode>
    <Folder mockData={mockData} />
  </StrictMode>,
  rootElement
);
```
Output:
```
root
  src
     components
        comp1
        comp2
     containers
     services
  public
```