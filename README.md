# Encapsulation-
Assignment
--Smart Door Access System for UMaT
----------------------------------
Staff class demonstrating encapsulation using a private attribute
and the @property decorator (instead of traditional getter/setter methods).

Design notes:
- s_name            -> public attribute, freely readable/writable.
- __access_code      -> private attribute, protected from direct modification
                         (Python name-mangles it to Staff_access_code).
- access_code (property) -> the @property/@setter pair is used to VALIDATE
                         and UPDATE the code. The getter itself refuses direct
                         access (it isn't safe to hand the code back to just
                         anyone who types staff.access_code), so viewing is
                         done through view_access_code(), which checks
                         authorization first.
