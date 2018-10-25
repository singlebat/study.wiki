1.如果一个Sobject里面出现了一个项目是数式。但是在SOQL中相对该数式项目进行合计。
if there is a formula field in a sobject ,and you want to do a summary in soql with this field.
你可以新建一个trigger，然后将数式里面的逻辑放到触发器里面，然后新建一个项目，将trigger处理完的结果插入该Sobject的新项目。
你就可以使用这个新项目进行合计操作了。

举例说明——————  account   contantName(formula)[logic]
               soql      group by contantName   ***** cant be executed
 you should do like this 
               account   NewcontantName()
               trigger{   NewcontantName=logic.result     }
               soql      group by NewcontantName