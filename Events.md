# Event Anatomy

HEAD
> - `Allowed_Region` : [ `"forest"` , `"river"` , `"hill"` , `...` ]
> - `Allowed_Daytime` : [ `"day"` , `"newmoon"` , `"halfmoon_g"` , `"halfmoon_l"` , `"fullmoon"` ]
> - `Allowed_Temp` : [ `-2` , `-1` , `0` , `1` , `2` ]
> - `Allowed_Weather` : [ `"clear"` , `"cloudy"` , `...` ]
> - `Activating_Tags` : [ `...` ]
> - `Deactivating_Tags` : [ `...` ]
> - `CW` : `false`
> - `Harsh` : `false`

- `Deactivating_Tags` overwrites `Activating_Tags`

BODY
> - `Titel` : `"Titel"`
> - `Desc` : `"Description"`
> - `Challenges` ___Multipliable___
>   - `Keyword` : `None` | `"Weapon"` | `...`
>   - `Attribute` : [ `"Strenght"` , `"Wisdom"` , `"Dexterity"` ]
>   - `Target` : `2`
>   - `Passed`
>     - `Desc` : `"Description"`
>     - `Loot` : ***TODO***
>     - `Afflictions`
>       - `Wound` : 0
>       - `Hunger` : 0
>       - `Hypothermia` : 0
>       - `Exhaustion` : 0
>   - `Failed`
>     - `Desc` : `"Description"`
>     - `Loot` : ***TODO***
>     - `Afflictions`
>       - `Wound` : 0
>       - `Hunger` : 0
>       - `Hypothermia` : 0
>       - `Exhaustion` : 0
> - `Finally`
>   - `Desc` : `"Description"`
>   - `Loot` : ***TODO***
>   - `Afflictions`
>     - `Wound` : 0
>     - `Hunger` : 0
>     - `Hypothermia` : 0
>     - `Exhaustion` : 0






