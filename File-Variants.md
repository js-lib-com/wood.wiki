
```bnf
variants    = +variant                   ; one or more variants
variant     = V-SEP (locale / viewport / device / orientation / style / theme)
locale      = language ?('-' country)    ; locale variant has language and optional country separated by dash
language    = 2ALPHA                     ; lower case ISO 639 alpha-2 language code 
country     = 2ALPHA                     ; upper case ISO 3166 alpha-2 country code
viewport    = (V-CODE / H-CODE) 3*4DIGIT ; viewport maximum width or height variant
device      = MOBILE / DESKTOP / TV-SET  ; the class of the device running web application
orientation = PORTRAIT / LANDSCAPE       ; device orientation 
style       = 1*APLHA S-CODE             ; site style variant has an arbitrary name with "-style" suffix
theme       = 1*APLHA T-CODE             ; site theme variant has an arbitrary name with "-theme" suffix

; terminal symbols definition
V-SEP     = "_"                          ; variant separator is underscore that is not valid in names
V-CODE    = "w"                          ; variant code for viewport maximum width
H-CODE    = "h"                          ; variant code for viewport maximum height
S-CODE    = "-style"                     ; site style variant code act as suffix
T-CODE    = "-theme"                     ; site theme variant code act as suffix
MOBILE    = "mobile"                     ; mobile device variant
DESKTOP   = "desktop"                    ; desktop device variant
TV-SET    = "tv-set"                     ; television set variant 
PORTRAIT  = "portrait"                   ; device is used in portrait mode, that is, vertical
LANDSCAPE = "landscape"                  ; device is used in landscape mode

; ALPHA and DIGIT are described by RFC5234, Appendix B.1
```
