Welcome to the greg wiki!

Basic usage of Greg:

Just POST this JSON to /greg/check

{
      "data" : "http://localhost/test-files/data.csv",
      "rules" : "http://localhost/test-files/rules.json"
}

where "data" points to a generic csv file with a header line (we are using the '|' (pipe) as separator char for now but we plan to generalize) and "rules" is a JSON array of rules expressed in Javascript syntax.
For instance:

[{
      "id" : "10",
      "text" : "[[0.7]] < 2010",
      "error_code" : "100",
      "update_val" : "0.7 = 2010"
},
{
      "id" : "20",
      "text" : "[[0.7]] > new Date().getFullYear()",
      "error_code" : "110",
      "update_val" : "0.7 = new Date().getFullYear()"
},
{
      "id" : "30",
      "text" : "( [[0.7]] == new Date().getFullYear() ) && ( [[0.6]] > new Date().getMonth() + 1 )",
      "error_code" : "120",
      "update_val" : "0.6 = new Date().getMonth() + 1"
}
]

This means that for rule #10 we want to check if the value of the 0.7 variable is lower than 2010. In this case the rule fails and we also want to inform the client of the correct value to assign to that variable in this case (2010).
For rule #20 we are taking advantage of the language statements to get the current year, so we can compare the variable value with it. If the check fails we need to update the variable value with the current year.