# Important Debugging Tips -
- $# jtf gives the function -
- $# uv gives the ID - gives parameters values and history flow of all the functions throughout the flow.
- DO pytests before pushing your changes
- Use JSON lint/editor before saving you code it helps in solving pytests and prettifying your code too, python test matrix.py is also a good option to verify the correctness of your code.
Steps for debugging-
1. relook the code on the basis of the error.
2. #$ uv check all the variables are in the correct format or not. Also confirm fn_history,pathways_params, parameters are correct and all of them are there or not.
3. Cloudwatch logs -
Give the id of the code and with it, use (variable name, Function name, error name other keywords u think necessary.
If stil you are out of clue then use, the time stamp u find earlier and search without any keyword/user id

Possible Mistakes-
Although it's clearly dependent on the experience of the matrix codes, one can follow these steps.
1. When it is failing, it is most probable that function failed because of you recent changes only, one wrong condition and/or python syntax error etc. So look back to your changes in function, there can also be cases when you have used poor syntax i.e. not according to allspark code like using formulae in a node. So confirm the same from earlier codes.
2. If it's giving a snapshot then you can try to decrypt the error code. if any python type of error is written then mostly there is an error in formula,var,eval sections of the codes.
3.

Tips and tricks-
A- Always try to use from a pre-written code, fewer chances of failure of your code, in terms of matrix syntax.
1.  If u r writing some complex list comprehension or other commands where u have constrained code writing or variable dependencies, you can once try these formula's, vars, evals in local. i.e write all the code in a string format and eval it in your local machine.
eval("[i for i in range(1,20,3)]")- this is what mostly happens, but there may be some chances of failures so always confirm your approach.
2. While firing any query confirm the variables and their numbers coz it is very much probable that %s and and elements in brackets are not matched well enough. Confirm the data type/template/lamba query also.

