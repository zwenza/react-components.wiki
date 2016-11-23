# Login

## Description
The login component provides a basic user interface for username
and password and a button to start the login.

## Usage
    export default class LoginTest extends Component {

      login = (username, password) => {
        console.log(username + ' ' + password);
      };

      render() {
        return (
          <Login handleLogin={this.login}/>
        );
      }

    }

## Props
_{function}      (mandatory)_ **handleLogin**:        get's called when the user clicks the login-button

_{value:string}  (optional)_  **buttonText**:         text of the register button

_{value:string}  (optional)_  **firstLabel**:         text of the label of the first input-field

_{value:string}  (optional)_  **secondLabel**:        text of the label of the second input-field

_{value:string}  (optional)_  **firstPlaceholder**:   placeholder of the first input-field

_{value:string}  (optional)_  **secondPlaceholder**:  placeholder of the second input-field