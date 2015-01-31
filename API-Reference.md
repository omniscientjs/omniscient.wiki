Given that:

```
var component = require('omniscient');
```

## `component([displayName, ][mixins, ]function (props, statics) { })`

The API of Omniscient is pretty simple, you create a component with a render function, and mixins if you need them. When using the created component, you can pass a cursor or an object as data to the component. If you simply pass a cursor, the cursor will be accessible on the `props.cursor` accessor. This data will be accessible in the render function of the component (as props). In the passed data object, if it's within the `statics` property, the changes won't get tracker (see below).

### Parameter Setup
```js
var MyComponent = component([displayName, ][mixins, ]function (props, statics) { });
MyComponent([key: String, ](Object: data | Cursor));
```

### Examples

```js
// Create component with display name MyComponentName
var MyComponent = component(function MyComponentName (props) {
  return (<div>Hello {props.cursor.get('name')}</div>);
});
React.render(MyComponent(myCursor), document.body);
```

Without cursor
```js
var MyComponent = component(function MyComponentName (props) {
  return (<div>Hello {props.name}</div>);
});
React.render(MyComponent({ name: 'Omniscient'), document.body);
```

As JSX
```js
var MyComponent = component(function MyComponentName (props) {
  return (<div>Hello {props.name}</div>);
}).jsx; // notice jsx
React.render(<MyComponent name={'Omniscient'} />, document.body);
```

With mixins:
```js
var myMixins = {
  componentDidMount: function () {
     // do something
  },
  componentDidUnmount: function () {
     // do something else
  }
};
var MyComponent = component(myMixins, function MyComponentName (props) {
  return (<div>Hello {props.name}</div>);
}).jsx; // notice jsx
React.render(<MyComponent name={'Omniscient'} />, document.body);
```

With multiple mixins (compositions):
```js
var someMixins = {
  componentDidMount: function () {
     // do something
  },
  componentDidUnmount: function () {
     // do something else
  }
};
var otherMixins = {
  doSomething: function (input) {
     // do something with input foo
  }
};

var mixins = [someMixins].concat(otherMixins);
var MyComponent = component(mixins, function MyComponentName (props) {
  this.doSomething('foo');
  return (<div>Hello {props.name}</div>);
}).jsx; // notice jsx
React.render(<MyComponent name={'Omniscient'} />, document.body);
```

#### With ES2015 syntax
```js
// Create component with display name MyComponentName
var MyComponent = component('MyComponentName', ({name}) => (<div>Hello {name}</div>));
React.render(<MyComponent name={'Omniscient'} />, document.body);
```
*Notice: As we can't use a named function, we can define component name as first argument.*

## `component.debug()`
Activate debugging. Debug when a component is rendered, and the decision of `shouldComponentUpdate`.


## `component.debug(pattern)`
Activate debugging. Pattern is a Regular Expression. Only log messages which matches passed regex.

### Example
Only show debug statements for components with key or name `MyComponent`.
```js
component.debug(/MyComponent/i)
```

## `component.debug(logFunction)`
Activate debug, and define how to log messages. Log all messages (do not filter on any regex.)

### Example

```js
component.debug(function (debugMessage) {
  saveMessageToFile(debugMessage);
});
```


## `component.debug(pattern, logFunction)`
Activate debug, for messages matching passed regex pattern and pass log message to `logFunction` instead of logging to `console.debug`.

### Example

```js
component.debug(/MyComponent/i, function (debugMessage) {
  saveMessageToFile(debugMessage);
});
```
