# HasPassword `interface`

**Namesepace** : `Thor\Security\Identity\HasPassword`



## Public methods

### function hasPassword()
Return true if this identity has a password.

#### Return type

bool### function isPassword()
Returns true if the specified clear password correspond this identity's password.

If hasPassword() === false, this method MUST return true.

#### Parameters

* string $clearPassword

#### Return type

bool
