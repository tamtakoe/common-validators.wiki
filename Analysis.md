/* Validate.js */
//Docs: http://validatejs.org/
//Allowes empty values
//Converts string to number (by default)
//Don't allow incorrect type
//Custom messages

//grouped (default)
{
    "username": ["Username can't be blank"],
    "password": ["Password must be at least 6 characters"]
}

//flat
["Username 'nicklas' is not allowed", "Password must be at least 6 characters"]

//detailed
{
    "attribute": "username",
    "value": "nicklas",
    "validator": "exclusion",
    "globalOptions": {
        "format": "detailed"
    },
    "attributes": {
        "username": "nicklas",
        "password": "bad"
    },
    "options": {
        "within": ["nicklas"],
        "message": "'%{value}' is not allowed"
    },
    "error": "Username 'nicklas' is not allowed"
  },
  {...}
}


/* Ruby on Rails validators */
//Docs: http://guides.rubyonrails.org/active_record_validations.html
//Allowes empty if `allow_blank`, `allow_nil` are enabled
//Conditional Validation `validates :card_number, presence: true, if:/unless: :paid_with_card?`
//Custom messages

//person.errors[:name]
["can't be blank", "is too short (minimum is 3 characters)"]


/* Zend 2 validators */
//Docs: http://framework.zend.com/manual/current/en/index.html#zend-validator
//Converts string to number
//Translating messages $validator->setTranslator($translate);
//setAllowEmpty(true) for skip validators if value is empty

//$valid->isValid($value);
true/false

//$validator->getMessages()
["The string 'word' is too short; it must be at least 8 characters"]


/* Simfony 2*/
//Docs: http://symfony.com/doc/current/book/validation.html
//Allowes empty values (null, '') for length min

//(string) $errors; //for debugging
'The violation message'

//$errors
[{
    message: 'The violation message',
    messageTemplate: 'The raw violation message',
    parameters: 'The parameters to substitute in the raw violation message',
    root: 'The value originally passed to the validator',
    propertyPath: 'The property path from the root value to the invalid value',
    invalidValue: 'The invalid value that caused this violation',
    plural: 'The number for determining the plural form when translating the message',
    code: 'The error code of the violation',
    constraint: 'The constraint whose validation caused the violation',
    cause: 'The cause of the violation'
}, {...}]


/* bean validation (Java)*/
//Docs: http://docs.jboss.org/hibernate/beanvalidation/spec/1.1/api/
//null element is valid for many validators

//returns
{
    value: 'value',
    message: 'message',
    groups: {},
    payload: {}
}

//returns [] in .list validators
[{...}, ...]


/* GitHub API */
//Docs: https://developer.github.com/v3/#client-errors
HTTP/1.1 422 Unprocessable Entity
Content-Length: 149

{
  "message": "Validation Failed",
  "errors": [
    {
      "resource": "Issue",
      "field": "title",
      "code": "missing_field"
    }
  ]
}


/* Google drive API */
//Docs: https://developers.google.com/drive/v3/web/handle-errors
{
  "error": {
    "errors": [
      {
        "domain": "global",
        "reason": "badRequest",
        "message": "Bad Request"
      }
    ],
    "code": 400,
    "message": "Bad Request"
  }
}