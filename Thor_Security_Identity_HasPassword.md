# HasPassword `interface`

**Namesepace** : `Thor\Security\Identity\HasPassword`



## Public methods

### function hasPassword : bool
Return true if this identity has a password.

### function isPassword : bool
Returns true if the specified clear password correspond this identity's password.

If hasPassword() === false, this method MUST return true.

#### Parameters

* string $clearPassword


