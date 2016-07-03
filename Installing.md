If you want to use classes locally. You can copy the contents of abap files to one include. You should add exception class to include.

```ABAP
CLASS zcx_invalid_json DEFINITION INHERITING FROM cx_static_check.
ENDCLASS.
```

If you want to use classes globally. You should create classes as below:
![zcl_mdp_json classes overview](https://raw.githubusercontent.com/wiki/fatihpense/zcl_mdp_json/images/classes-overview.png)


