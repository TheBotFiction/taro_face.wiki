# React
```js
class X extends Component {
  // Static come before constructor
  static propTypes = {}

  constructor (props) {
    super(props)
    // [Required] Bind context for the action in constructor, not in JSX
    this.actionName = this.actionName.bind(this)
    // [Optional] Bind context to helpers in constructor
    this._helperX   = this._helperX.bind(this)
    /**
     * In case of the initial state depends on props, assign it inside
     * constructor. Otherwise, don't assign it here.
     * this.state = {
     *   initial: this.props.someValue
     * }
     */
  }
  
  state = {
    initial: "initial-value"
  }

  actionName () {
    // Able to access this here
  }
  
  render () {
    return (
      <button onClick={this.actionName}>
        { this._helperX() }
      </button>
    )
  }

  // Helpers should come after the render method
  _helperX (label) {
    switch (label) {
      case "XXX":
        return "JAV"
      case "CANDY":
        return "Sweety"
      default:
        return "Action!"
    }
  }
}
```