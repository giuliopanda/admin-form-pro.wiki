A calculated field is data that is created directly from a formula.

If the calculated field is generated in the input form the field is saved in the database.

If the calculated field is generated in the list, it is recalculated every time a data is displayed.

Find the list of attributes in the plugin's internal documentation.

# Calculated fields on entry forms.
Create a list starting from a new table. Now you can create new fields and select "calculated field" as type. Once selected, a textarea will appear a little further down where you can write the formula: "Calculated Field: formula".
![export](https://github.com/giuliopanda/repo/blob/main/database_press_screenshot_08.png)

To retrieve the other columns of the same record in a form you must use the shortened name of the table that you find at the beginning of the table as a reference. Then add the column name and finally any attributes
```
[%mytable.column attributes]
```
The name you can use to refer to that table is at the top of the form. In the examples I use mytable.

![export](https://github.com/giuliopanda/repo/blob/main/database_press_screenshot_09.png)


**If the attributes have a value the = is used without putting spaces**
```
[%mytable.column attribute=value]
```
If the value has spaces, double quotes are used.
```
[%mytable.column attribute="my value"]
```
You can simply concatenate two fields for example by making them all uppercase
```
[%mytable.column uppercase] [%mytable.column2 uppercase]
```

# Use calculated fields in lists

In lists, calculated fields are always retrieved in the data variable
```
[%data.column attribute=value]
```

If there is post_id or user_id in the record you can show the other post or user data
```
[^POST.title id=[%data.post_id]]
```


# Advanced examples of calculated fields
In the examples I always use [%mytable as root, but if you are in an entry form you have to replace it with the table alias name, if you are in a view page you have to replace it with [%data

For example, if you have the date of birth in a field called born_date you can tell how old he is with this simple formula
```
[^NOW datediff-year=[%mytable.born_date]]
```

You can check if any conditions are met. With MATH it returns 0 or 1. In this case if the text is between 20 and 50 characters.
```
[^MATH [%mytable.title length] > 20 AND [%mytable.title length]  < 50]
```

Or you can use if to display some text.
```
[^IF [%mytable.title length] > 20 AND [%mytable.title length]  < 50 ]
    [^RETURN publish]
[^ELSE]
    [^RETURN draft]
[^ENDIF]
```
which can be written more succinctly as:
```
[%["draft","publish"] get=[^MATH [%mytable.title length] > 20 AND [%mytable.title length]  <50]]
```