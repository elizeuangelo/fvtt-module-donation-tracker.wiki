The API can be accessed using `game.membership` once the game state is `ready` and its logic is very simple:

`game.membership.membershipsInfo` - Displays general information about how memberships work within the world, including the membership levels in ascending order
```
{
    "base_currency": "USD",
    "period": "30 days",
    "levels": [
        {
            "id": "0pDpXqmqjBrvY6Mm",
            "name": "tier 1",
            "accrued": 1,
            "description": ""
        },
        {
            "id": "BHGosfdxwVNcKb1T",
            "name": "tier 3",
            "accrued": 2,
            "description": ""
        },
        {
            "id": "U9c5NmVXvk7SMuzK",
            "name": "tier 4",
            "accrued": 20,
            "description": ""
        },
        {
            "id": "UkTRMSAmGKi34Iwa",
            "name": "tier 5",
            "accrued": 50,
            "description": ""
        },
        {
            "id": "fhDPBwEBtHbHFMvN",
            "name": "tier 6",
            "accrued": 255,
            "description": ""
        }
    ]
}
```

`game.membership.permissions` - Lists the memberships levels as identified by their ID, each membership has a unique ID. `NONE` is the default assignment for non-members. Example:
```
{
    "NONE": -1,
    "0pDpXqmqjBrvY6Mm": 0,
    "BHGosfdxwVNcKb1T": 1,
    "U9c5NmVXvk7SMuzK": 2,
    "UkTRMSAmGKi34Iwa": 3,
    "fhDPBwEBtHbHFMvN": 4
}
```
`await game.membership.membershipLevel(): number` - (Async) Retrieves the user membership level as an integer

`await game.membership.hasPermission(ID: string): boolean` - (Async) Retrieves information wether the user has access to the specific permission ID
