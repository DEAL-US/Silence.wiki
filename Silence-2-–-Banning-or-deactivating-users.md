If you wish to ban users from logging in while still retaining their information in your database, you can add an aditional column in your users table with a boolean attribute denoting whether they are active/allowed to log in or not.

You can specify the name of this column in the settings of your project, under the `active_status` attribute of the `USER_AUTH_DATA` parameter. For example, if the column's name is `isActive`, a possible configuration would be:

```py
USER_AUTH_DATA = {
    "table": "Employees",
    "identifier": "email",
    "password": "password",
    "active_status": "isActive",
}
```

Once this column has specified, Silence will only allow users who are active to log in.

This behavior can also be turned off using the `CHECK_USER_IS_ACTIVE` [configuration parameter](Silence-2-–-Available-configuration-settings).
