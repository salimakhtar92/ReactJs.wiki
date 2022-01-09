# Dynamic Fields Creation with Validation rules from a JSON file

```

import React, {useState} from 'react';

const FIELDS = [
  {
    fieldName: 'firstName',
    labelName: 'First Name',
    inputType: 'text',
    isMandatory: true
  },
  {
    fieldName: 'lastName',
    labelName: 'Last Name',
    inputType: 'text',
    isMandatory: false
  },
  {
    fieldName: 'age',
    labelName: 'Age',
    inputType: 'number',
    isMandatory: true
  }
];

class Validator {
  constructor(rules) {
    this.validationRules = rules;
  }

  validate = (state) => {
    console.log('state->>', state);
    let vRules = this.validationRules;
      let validations = this.valid(vRules);
      console.log('validations->',validations)
      const keys = Object.keys(state);
    if(keys.length > 1) {
      vRules.forEach(rule => {
        const fieldValue = state[rule.fieldName];
        if(!fieldValue) {
          this.inValid(validations, rule);
        }
      });
    } else {
      const key = keys[0];
      vRules = vRules.filter(field => field.fieldName === key);
      const fieldValue = state[key];
        if(!fieldValue) {
          this.inValid(validations, vRules[0]);
        }
    }
    return validations
  }
  valid = (rules) => {
    const validationObject = {isValid: true};
    rules.forEach(rule => {
      validationObject[rule.fieldName] = {isInvalid: false, message: ''};
    });
    return validationObject;
  }
  
  inValid = (validations, rule) => {
    validations.isValid = false;
    validations[rule.fieldName] = {isInvalid: true, message: rule.message};
  }
}


const ceateValidationRules = () => {
  return FIELDS.filter(field => field.isMandatory).map(field => ({
    fieldName: field.fieldName,
    message: `${field.labelName} is required`
  }));
}

export default function App() {
  const validator = new Validator(ceateValidationRules());
  const [requestObject, setRequestObject] = useState({});
  const [validations, setValidations] = useState({});

  const onChangeHandler = (event) => {
    const {id, value} = event.target;
    requestObject[id] = value;
    setRequestObject(requestObject);
    const validations = validator.validate(requestObject);
    setValidations(validations);
  }

  const onSubmitHandler = () => {
    const requestParams = {
          fieldName: '',
          lastName : '',
          age: '',
      ...requestObject
    }
    const validations = validator.validate(requestParams);
    setValidations(validations);
    setRequestObject(requestParams)
  }
  console.log(validations)
  return (
    <div className="App">
      <h1>Hello CodeSandbox</h1>
      <h2>Start editing to see some magic happen!</h2>
      {
        FIELDS.map(field => (
          <div key={field.fieldName}>
            <label>{field.labelName}</label>
            <input 
              type={field.inputType}
              id={field.fieldName}
              name={field.fieldName}
              value={requestObject[field.fieldName]}
              onChange={onChangeHandler}
            />
            {validations[field.fieldName] && validations[field.fieldName].isInvalid && (
              <p>{validations[field.fieldName].message}</p>
            )}
          </div>
        ))
      }
      <button onClick={onSubmitHandler}>Submit</button>
    </div>
  );
}

```