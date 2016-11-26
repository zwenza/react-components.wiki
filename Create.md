# Create

## Description
the create component is a component to create a new object of the given model prop.

the component will automatically analyse the model object and create user-inputs for it's properties.
After the user clicked the create-button the handleCreate method will get called with the new model-object.

**important**: the component will check the model and decide if it should render a testfield or checkbox based on
the type of value given in the model-prop property. so think about the values of the model passing as prop to
the component!

## Usage
    export default class CreateImplementation extends Component {

      create= (object) => {
        console.log(object);
      };

      render() {
        return (
          <Create handleCreate={this.create} model={{username:'', password:'', checkedAGB:false}}/>
        );
      }

    }

## Props
    // gets called when the user wants to create the object
    handleCreate: React.PropTypes.func.isRequired,
    // model object which should be created
    model: React.PropTypes.object.isRequired,
    // text of the button to create the object
    createButtonText: React.PropTypes.string