```
class Validation {
  constructor(rules) {
    this.validationRules = rules;
  }

  validate(state) {
    let validation = this.valid(this.validationRules);
    this.validationRules.forEach(rule => {
      if(!validation[rule.field].isInvalid) {
        const fieldValue = state[rule.field];
        const validationMethod = rule.method;
        if(validationMethod(fieldValue) !== rule.validWhen){
          this.inValid(validation, rule);
        }
      }
    });
    return validation;
  }

  inValid(validation, rule) {
    validation[rule.field] = {isInvalid: true, message: rule.message};
    validation.isValid = false;
  }

  valid(rules) {
    const validation = {};
    rules.forEach(rule => {
      validation[rule.field] = {isInvalid: false, message: ''};
    });

    return {isValid: true, ...validation};
  }
}

export default Validation;
```