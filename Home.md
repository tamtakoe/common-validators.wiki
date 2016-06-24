- [ ] Do we need sometimes to specify validators order? Should we break validation chain if some validation fails?

====

- [ ] Which validators should be in library?

====

- [ ] Whether the validator to validate the empty/not exists values and values are not a suitable type?  
➕ validators become simpler  
➕ most of validators return one type of message  
➕ you don't need to duplicate type or empty validation in every validator  
➖ you need to combine validators in apllication. In fact type validator becomes mandatory in any situations  

====

- [ ] How to validate incorrect type/empty values in other validators (use this.validatorName or [validator1, validator2] format)

====

- [ ] What should be the strict (==/===) default setting for min, max, equal etc. validators?

====

- [ ] What should be validator names?

Common
- custom
- validate
- required | presence | empty

Types
- object
- array
- number
- integer
- string
- date
- boolean
- null

Equality (valid if value is empty)
- equal (strict)
- confirm (strict)

Numbers (valid if value is not number or empty)
- max
- min
- range (from, to)
- odd
- even
- divisible

Length (valid if value is not string or not array or empty)
- maxLength
- minLength
- rangeLength
- equalLength

RegExp (valid if value is not string or empty)
- pattern | format

White and black list (valid if value is empty)
- inclusion
- exclusion

Date and time (valid if value is not valid date)
- maxDateTime
- minDateTime
- rangeDateTime
- equalDateTime
- maxDate
- minDate
- rangeDate
- equalDate

Web (valid if value is not string or empty)
- email
- url (allowLocal)

====

- [x] What should be compared value name?

- rule ?
- comparedValue
- **arg**
- argument
- target

эталон
- standard
- model
- etalon
- gage
- sample
- master form
- base

критерий
- criterion
- canon
- yardstick
- norm
- test
- benchmark

ограничение
- limitation
- restriction
- constraint
- restraint
- curb

шаблон
- templet
- mask

