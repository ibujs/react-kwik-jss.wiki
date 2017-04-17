# API Docs
This is where we detail all the APIs.
## Default export.
By default, react-kwik-jss exports an object with all the functions below inside, enabling you to import react-kwik-jss and use it like this:
```javascript
// ES6 module syntax
import react-kwik-jss from "react-kwik-jss";
// Or alternatively, in ES5
const react-kwik-jss = require("react-kwik-jss");
// Then access functions like so.
const myStyleSheet = react-kwik-jss.newStyleSheet("randomReactComponent", { someRandomID: {someProperty: 1} });
```
## Exported functions.
### `function newStyleSheet(ReactComponentName: string, styleSheet: Object)`
Function: Creates a new stylesheet for usage.

Parameters:
- ReactComponentName must be substituted with the name of the React component your stylesheet will apply to.
- styleSheet must be substituted with your JSS stylesheet object.

Usage:
```javascript
const myAwesomeStyleSheet = newStyleSheet("myAwesomeReactComponent", {
  root: {
    marginTop: 30,
  },
  test: {
    width: "5%",
  },
});
```
### `function classes(context: Object, styleSheet: Object)`
Function: Returns all the classes which will be styled by your stylesheet.

Parameters:
- context must be substituted with your React context object, for example `this.context` in a class-based component.
- styleSheet must be substituted with the stylesheet defined by the function `newStyleSheet`.

Usage:
```javascript
// In a stateless component.
export function StatelessComponent(props, context) {
  const myClasses = classes(context, myAwesomeStyleSheet);
  return (
    <div className={myClasses.root}>
      <p className={myClasses.test}>Hello!</p>
    </div>
  );
}
// In a stateful component.
export class Test extends React.Component {
  constructor(props, context) {
    super(props, context);
  }

  render() {
    const myClasses = classes(this.context, myAwesomeStyleSheet);
    return (
      <div className={myClasses.root}>
        <p className={myClasses.test}>Hello!</p>
      </div>
    );
  }
}
```