##  ``![reactjs tutorial](http://i.ytimg.com/vi/8HkVHbJZeWY/maxresdefault.jpg)``
React Components

Components are the smallest, yet most fundamental part of React. They’re similar, in concepts, to things like widgets and modules. React defines itself as a library for building user interfaces. As such, when you think of a user interface you want to build (with React), you need to think of it in terms of the smallest possible components that you can define.
These components include code which defines how DOM elements are created and how users can interact with them. Components can be defined purely in JavaScript or they can be defined in a superset (or extended variation) of JavaScript called JSX. If you decide to use JSX for your component definitions, you may also need a compiler application, but we’ll get to that in a minute.
We’re going to be referring to pure JavaScript as JS and the React version of JavaScript as JSX.
You can find the accompanying source-code, for this tutorial, at:https://github.com/formativ/tutorial-react-components.
Please post any errors you find, or questions you have as comments on this article or as issues on GitHub.
Thanks to Pete Hunt for helping to improve this!
Embedded HTML
If you’ve been developing websites for a while, you may have flinched when I spoke about using HTML within your JavaScript. For the longest time, a development paradigm has existed which says that you should split HTML and JavaScript. Words like unobtrusive have been repurposed to express this kind of separation. That is exactly how I felt, until I started working with React.
The reason this paradigm exists is to decrease coupling (how much things depend on each other) and increase cohesion (how well different things work together). So we have created an environment in which we try our best to make HTML (and templates) as free of logic as possible. We then need to attach behaviour to this in the form of external scripts.
There are trade-offs with this approach to doing things. For starters, it takes more effort trying to keep these two things separate. There are many template engines and languages. There are also many template parsers to handle them all. And yet these languages (with the exception of HTML) still seem to include a modicum of logical operations…
Additionally, when we need to modify the contents of a web page, via JavaScript, we have to know about HTML and/or templates. How else can we know what to display and where to display it? We could load external templates, via additional HTTP requests, but how would we know where to put it without some knowledge of the DOM? We could load templates embedded within special script tags, but we would first need to fetch the contents of those script tags.
This brings us to the biggest problem with the separation of HTML and JavaScript: The only way we can get elements to attach behaviour to, and read data from, is by knowing about HTML elements in the document. Libraries like jQuery are built around the idea that HTML elements are only a CSS selector away from JavaScript.
These points from from a presentation I found at:http://www.slideshare.net/floydophone/react-preso-v2.
Components
Hopefully you’re willing to try this whole embedded HTML thing. In case not, I will create JS examples along with the JSX examples in this tutorial Let’s look at a simple component, just to get a feel for how one defines them:
/**
 * @jsx React.DOM
 */
  
var HelloWorld = React.createClass({
  render : function() {
    return <div>hello world!</div>;
  }
});

React.renderComponent(
  <HelloWorld />,
  document.body
);
The same code, in pure JavaScript looks much the same:
var HelloWorld = React.createClass({
  render : function() {
    return React.DOM.div({
      children : "hello world!"
    });
  }
});

React.renderComponent(
  HelloWorld({}),
  document.body
);
This is possible because JSX isn’t run directly in the browser. It may look that way in some examples, but there’s a script which converts JSX syntax into JS. For this to work, all the special JSX syntax needs to have a JS implementation. When you’re developing in JSX, you’re really just developing in an extended version of JavaScript.
You may also notice that the comment we began with, which had @jsx React.DOM in it, wasn’t required in the JS implementation. This is because the parser needs to see that in order for it to convert the JSX syntax to JS. Whether you are loading JSX from script elements within the same document, or loading external JSX scripts, you should always include this comment at the top of the script file.
The @jsx directive will allow you to run the parser tool on all your JS and JSX scripts, affecting only the JSX scripts.
Ignoring the React.DOM.div stuff, there’s not a lot to defining a component. Components will most often generate HTML for an interface. This is why we defined a render() method (on the JSON object we passed to the React.createClass() method).
Don’t be confused by the empty JSON object we pass to the HelloWorld() method. This gets handled in a different way, which we’ll see in later tutorials.
When we return, from within a render() method, we’re showing React what we want to component’s generated HTML to look like. There are a few different kinds of data that can be returned from within a render() method, but you will most often see DOM elements (or components) being returned.
You can find more examples of this in the React download, at:http://facebook.github.io/react/downloads.html.
Rendering Multiple Components
Another common question is how to return multiple components from within a single render() method. The trick is that only one component can be returned, at a time. To return multiple, they must be wrapped within a container element. This is because of how the JS methods work. Let’s look at some JSX code:
/**
 * @jsx React.DOM
 */
  
var HelloWorld = React.createClass({
  render : function() {
    return <span>hello</span><span> world!</span>;
  }
});

React.renderComponent(
  <HelloWorld />,
  document.body
);
This looks harmless enough. Instead of returning a single span, we want to return two. Look back to the previous JS implementation to see if you can figure out what’s wrong with this.
If we were to try and imagine what this would look like in JS (because no compiler should allow that), it might look something like this:
var HelloWorld = React.createClass({
  render : function() {
    return React.DOM.span({
      children : "hello"
    })React.DOM.span({
      children : " world!"
    });
  }
});

React.renderComponent(
  HelloWorld({}),
  document.body
);
You see what’s happening with the two calls to the React.DOM.span()method? Without something to wrap those elements, in a sensible manner, all we can expect is an error. So how can we achieve this? We can wrap them in a container element:
/**
 * @jsx React.DOM
 */
  
var HelloWorld = React.createClass({
  render : function() {
    return <div><span>hello</span><span> world!</span></div>;
  }
});

React.renderComponent(
  <HelloWorld />,
  document.body
);
This will work, and translates into a reasonable JS equivalent:
var HelloWorld = React.createClass({
  render : function() {
    return React.DOM.div({
      children : [
        React.DOM.span({
          children : "hello"
        }),
        React.DOM.span({
          children : " world!"
        })
      ]
    });
  }
});

React.renderComponent(
  HelloWorld({}),
  document.body
);
Wrapping the span elements in a container div element equates to them being passed as children in an array.
Hopefully you’re beginning to see the value of JSX over the traditional JavaScript approach. Considering you’re still talking about div’s and span’s, it boils down to the same thing. Only shorter.
Compiling JSX
If you look at the accompanying source-code, you will see how easy it is to embed and use JSX in your web pages. If you plan on using JSX in production systems, you will no doubt consider compiling the JSX files to JS files. There’s a tool you can use for this, and to install it you need to run the command:
npm install -g react-tools
This assumes you already have NodeJS and NPM installed. If not, there areresources to teach you how to do that.
Once that’s done, you should be able to run the following command:
jsx --watch src/ build/
This command will watch for file changes, in the src/ directory, and compile the corresponding .js files into the build/ directory. There are other uses for this command, but that’s a subject for another time!
You can find more information, about the tools available, at:http://facebook.github.io/react/docs/tooling-integration.html.
Conclusion
Components are at the heart of React, and understanding them is essential to understanding how to build solid React interfaces. We’ve taken a brief look at a few examples, but there’s so much more to components. Stay tuned!
If you enjoyed this tutorial; it would be helpful if you could click theRecommend button and share it with other developers.

 
React Properties

Last time we looked at components, which are the building blocks of any React-powered interface. Today we will continue to explore them, with a focus on how to customise them.
There are a few ways in which React components can be customised, but we’re going pay particular attention to properties. Properties are to React components what attributes are to HTML elements. In fact, their most basic use is in the form of attributes, in JSX.
You can find the accompanying source-code, for this tutorial, at:https://github.com/formativ/tutorial-react-properties.
Please post any errors you find, or questions you have as comments on this article or as issues on GitHub.
Thanks to Christoph Pojer and Paul O’Shannessy for helping to improve this!
Defining Properties
If you’re familiar with HTML (and you really should be for this tutorial to make sense) then you know that HTML elements can be customised by the attribute values contained in the opening tag.
Given a simple component:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  render : function() {
    return <div>hello world!</div>;
  }
});

React.renderComponent(
  <InterfaceComponent />,
  document.body
);
We can change the behaviour of this component by altering the contents of the render() method. What if we wanted the behaviour to changed, based on external information? We can use properties!
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  render : function() {
    return <div>hello {this.props.name}!</div>;
  }
});

React.renderComponent(
  <InterfaceComponent name="chris" />,
  document.body
);
I wasn’t kidding when I said that properties were like attributes. In JSX they can be defined as attributes. Let’s break this example down:
React.renderComponent(
  <InterfaceComponent name="chris" />,
  document.body
);
When we provide a name attribute (and value) this gets passed along to the component. If you come from a history of Object Oriented Programming languages, you may think that these properties are passed to a constructor and that you need to manage them from there. Don’t fall into this trap!
They are actually passed to a constructor, but you should never try to override this behaviour with your own constructor functionality. You should only use these values from this.props:
var InterfaceComponent = React.createClass({
  render : function() {
    return <div>hello {this.props.name}!</div>;
  }
});
You may be wondering what the curly braces are for. They drop out of the HTML-like syntax into JavaScript evaluation mode. We’ll see how that can be used to great effect in future tutorials, but what’s important for now is that defined properties can be accessed via this.props.
You can also define hyphen-separated property names. You will have to use array access to pull them out of this.props though.
Supported Elements
So far we’ve used div, span and our own components. It’s helpful to know which HTML elements have been implemented as React components (and are therefore instantiable with JSX element syntax).
Here’s a list of supported HTML elements:
a abbr address area article aside audio b base bdi bdo big blockquote body br button canvas caption cite code col colgroup data datalist dd del details dfn div dl dt em embed fieldset figcaption figure footer form h1 h2 h3 h4 h5 h6 head header hr html i iframe img input ins kbd keygen label legend li link main map mark menu menuitem meta meter nav noscript object ol optgroup option output p param pre progress q rp rt ruby s samp script section select small source span strong style sub summary sup table tbody td textarea tfoot th thead time title tr track u ul var video wbr
Supported Attributes
As you might expect, most of the attributes that can be found in regular HTML are supported in JSX:
accept accessKey action allowFullScreen allowTransparency alt autoCapitalize autoComplete autoFocus autoPlay cellPadding cellSpacing charSet checked className colSpan content contentEditable contextMenu controls data dateTime dir disabled draggable encType form frameBorder height hidden href htmlFor httpEquiv icon id label lang list loop max maxLength method min multiple name pattern placeholder poster preload radioGroup readOnly rel required role rowSpan scrollLeft scrollTop selected size spellCheck src step style tabIndex target title type value width wmode
You may notice, from this list, that attributes usually specified in hyphen-case (HTML) are supported in camelCase (JSX). That’s not to say that you can only use camelCase for your own attributes. It’s simply a design decision which allows for this.props.* access.
There are a few exceptions to the way HTML attributes usually work (other than the case difference we’ve already covered):
1.	The style attribute doesn’t accept strings. You can specify a JavaScript object with keys that correspond to the camelCase CSS property names. We’ll see an example of this shortly.
2.	Events can be assigned (following the W3C specification) using attributes like onClick and onChange.
3.	the onChange event is triggered when the element’s value changes. This differs from some browsers which need the element to blur beforeonChange is triggered.
There are other differences, but we’ll look at them as we continue in the series.
You can find out more support details at:http://facebook.github.io/react/docs/tags-and-attributes.html.
Validating Properties
There’s a handy property you can set (on new component definitions) which will allow you to control the presence and/or type of properties:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  propTypes: {
    name    : React.PropTypes.string,
    visible : React.PropTypes.bool.isRequired,
    before  : function(props, propName, componentName) {
      if (!(propName in props)) {
        throw new Error("before must be set.");
      }

      var now = new Date();

      if (now.getTime() >= props[propName].getTime()) {
        throw new Error("before must be set to a later date.");
      }
    }
  },
  render : function() {
    return <div>hello {this.props.name}!</div>;
  }
});

React.renderComponent(
  <InterfaceComponent
    name="chris"
    visible={true}
    before={new Date(Date.now() + 1000)} />,
  document.body
);
You can validate the type of properties by providing any of the types inReact.PropTypes.*. To make a property required, append .isRequired to the type. You can also define a callback function in which you perform specific validation against the provided properties. In this cause I check that the before property is provided and that it is a date beyond the current date/time.
You can also use React.PropTypes.instanceOf(SomeClass) to compare a property against a defined class, but you shouldn’t need to use this as much as the standard data types and callback functions.
You can find out more about property type validation at:http://facebook.github.io/react/docs/reusable-components.html.
Setting Property Defaults
Let’s look at how to set default property values, that can be overridden by properties passed in initialisation:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  getDefaultProps : function() {
    return {
      "firstName" : "chris",
      "lastName"  : "pitt"
    };
  },
  render : function() {
    return <div>
      hello {this.props.firstName + " " + this.props.lastName}
    </div>;
  }
});

React.renderComponent(
  <InterfaceComponent />,
  document.body
);
The getDefaultProps() method must return an object. The contents of that object are up to you, but they will get overwritten by properties provided in initialisation.
You can find out more about default properties at:http://facebook.github.io/react/docs/component-specs.html#getdefaultprops.
Transferring Properties
When you are working with multiple components, in a hierarchy, there may be occasion for sending properties down the structural tree. This has the benefit of reducing code duplication…
/**
 * @jsx React.DOM
 */

var ChildComponent = React.createClass({
  render : function() {
    return <div style={{
      color      : this.props.color,
      background : this.props.background
    }}>
      I am {this.props.color}
    </div>
  }
});
  
var ParentComponent = React.createClass({
  render : function() {
    return this.transferPropsTo(
      <ChildComponent background={null} />
    );
  }
});

React.renderComponent(
  <ParentComponent color="blue" background="red" />,
  document.body
);
In this example we can see how the transferPropsTo() method will pass all the properties of a parent component to a child component. That is unless we explicitly set the value of a child component’s property, as we did for background.
Be careful when using this approach to passing properties around. You may inadvertently create a dependency between your parent and child components. It’s usually better just to explicit pass properties when instantiating child components.
Conclusion:
Properties are what turn dull components into configurable interface elements. They are key to component reuse and help immensely with nested component design. We’ve seen most of how properties can be used, but there’s still loads more to components. Keep reading.
If you enjoyed this tutorial; it would be helpful if you could click theRecommend button and share it with other developers.

 
React State

Last time we looked at how to use properties, to affect the initial rendering of components. Today we’ll take a look at how to use state, how it differs from properties and some things you should consider when using state.
Like properties, state affects how a component behaves and renders. Unlike properties, there’s no way to define what state should be applied to components via JSX…
You can find the accompanying source-code, for this tutorial, at:https://github.com/formativ/tutorial-react-state.
Please post any errors you find, or questions you have as comments on this article or as issues on GitHub.
Thanks to Pete Hunt, Ben Alpert and Christopher Chedeau for helping to improve this!
Properties vs. State
Properties are defined when components are created, whether by JSX or by pure JavaScript. State, on the other hand, is only seen on the inside of component definitions. This is the first, and most important difference between the two.
When you think of properties, you should be thinking of component initialisation. When you think of state, you should think of an internal data-set which affects the rendering of components.
There are ways to validate the presence and type of properties, but there is no such mechanism for state. You, as the developer of a component, are the only person who should know what state your component needs, and the correct data types which should be accepted/provided.
State should be considered private data.
Setting Initial State
Before we can use state, we need to declare a default set of values for the initial state. This is done by defining a method called getInitialState() and returning an object:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  getInitialState : function() {
    return {
      name : "chris",
      job  : "developer"
    };
  },
  render : function() {
    return <div>
      My name is {this.state.name}
      and I am a {this.state.job}.
    </div>;
  }
});

React.renderComponent(
  <InterfaceComponent />,
  document.body
);
This method tells the component which values should be available from the first render cycle, until the state values are changed. You should never try to use state values without first declaring them in this manner.
Setting State
Setting state should only be done from inside the component. As mentioned, state should be treated as private data, but there are times when you may need to update it. This is how that is done:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  getInitialState : function() {
    return {
      name : "chris"
    };
  },
  handleClick : function() {
    this.setState({
      name : "bob"
    });
  },
  render : function() {
    return <div onClick={this.handleClick}>
      hello {this.state.name}
    </div>;
  }
});

React.renderComponent(
  <InterfaceComponent />,
  document.body
);
You cannot set new state values until the component has been mounted. This happens when it’s passed (whether directly or by nesting it) to theReact.renderComponent() method. Then again, why would you need to?
Setting state in this way is only really needed when your component’s rendering and behaviour depends on outside factors. We’ll look at examples of that later on in the series.
Replacing State
It’s also possible to replace values in the state by using the replaceState()method. Let’s look at an example of this:
/**
 * @jsx React.DOM
 */
  
var InterfaceComponent = React.createClass({
  getInitialState : function() {
    return {
      first : "chris",
      last  : "pitt"
    };
  },
  handleClick : function() {
    this.replaceState({
      first : "bob"
    });
  },
  render : function() {
    return <div onClick={this.handleClick}>
      hello { this.state.first + " " + this.state.last }
    </div>;
  }
});
The replaceState() method is for when you want to clear out the values already in state, and add new ones.
Avoiding State
The use of state should be as limited as it can get. When you use state, you run the risk of introducing a number of (sometimes subtle) errors in the behaviour and rendering of your components.
If you decide to use properties to define your initial state; your properties might change, leaving your initial state calculations based on stale data. You also introduce tight coupling between the properties that need to be defined, and the internal state of the component.
A general rule is not to use state for static components. If you component does not need to change, based on external factors, then do not use state. It’s better to calculate rendered values in the render() method.
You can learn more about the correct use of state at: http://facebook.github.io/
react/blog/2013/11/05/thinking-in-react.html.
Conclusion
State is a double-edged sword. On the one hand, it’s useful for sanely controlling internal data. On the other, it can lead to all sorts of mayhem, if not properly controlled. Use it wisely!
If you’re unsure of whether or not you should be using state, get onto IRC and ask! You can usually find someone there, at all hours, who will be willing to help. You can find us on #reactjs (Freenode).
If you enjoyed this tutorial; it would be helpful if you could click theRecommend button and share it with other developers.



