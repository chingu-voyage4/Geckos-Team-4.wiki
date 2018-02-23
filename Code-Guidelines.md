## Coding conventions
To make our code base consistent, we have chosen to make use of coding conventions. We believe this will help enforce good habits. Developers spend more time reading code than developing it, as such we stress good documentation and highly readable code. We value:

* Good documentation.
* Good communication between team members. We appreciate speaking out and asking for help when in need.
* We follow these coding guidelines outlined below

### HTML

* No JS is allowed in HTML. All JavaScript code must be in JavaScript file.
* No inline CSS is allowed. All CSS code must be in a CSS file.
* class and id names should be short, simple and lowercased e.g id = 'button-primary'.
* Large sections of code must be preceded by a one-line comment e.g <!-- Section name, built by Contributor -->
* Small sections of code within large sections should be separated by a one-line comment e.g <!-- short name --> 

### CSS

* Id selectors are only used for JS. Never use an id selector for CSS styles
* Class selectors are used for CSS styles

### JavaScript
> Coding conventions are not used by computers. 

> Most rules have little impact on the execution of programs.

> Indentation and extra spaces are not significant in small scripts.

> For code in development, readability should be preferred. Larger production scripts should be minified. 

-- <cite>w3schools</cite>

We advocate Don't Repeat Yourself (DRY) code as much as possible. Aim for modularity.

#### Identifier names (Classes, Variables and Functions)
We make use of camelCase for our variable and function names. Class names should in mixed case with the first letter of each internal word capitalized.

Use nouns for class names while functions should be verbs. Variable names should be short yet meaningful.

<pre>
var variableName = Value;
</pre>

<pre>
class Person extends React.Component{
  render(){
    return 'Hello World'
  }
}
</pre>

#### Code indentation
Indent inner blocks of code by 4 spaces.
<pre>
function calculateInterest(principal, rate, time){
    return (principal * rate * time) / 100
}
</pre>

#### Commenting
Methods should be commented with a brief description using the JSDoc style comments

<pre>
/**
 * Return the sum of a & b
 * @param a - some number value
 * @param b - some number value
 */
public addAAndB = ( a: number, b: number ) => {

    return a + b;

}
</pre>

#### Git
* Commit messages for git should be meaningful and explain the changes that have been made
* Each member should work in their own separate forked version of the project with a separate branch and raise a Pull Request when its time to contribute the changes
* Any git merge conflicts and questions regarding the master branch should be discussed with the team before any big changes are made.