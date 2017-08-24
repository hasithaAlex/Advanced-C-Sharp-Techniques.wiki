Indexers provide a way to access a class or struct in the same way as an array. For example, you can have a class that represents a single department in a company. The class could contain the names of all employees in the department, and indexers could allow you to access these names as follows:

<pre>
sales[0] = "Nikki";
sales[1] = "Becky";
</pre>
Indexers are enabled by defining a property with the following signature, for example, in the class definition:
<pre>
public string this [int index]  //indexer
</pre>


You then provide get and set methods as you would for a normal property, and it is these accessors that specify what internal member is referred to when the indexer is used.
In the following simple example, you create a class called Department that uses indexers to access the employees in that department, internally represented as an array of strings:

<pre>
public class Department
{
    private string name;
    private const int MAX_EMPLOYEES = 10;
    private string[] employees = new string[MAX_EMPLOYEES];  //employee array 

    public Department(string departmentName)  //constructor
    {
        name = departmentName;
    }

    public string this [int index]  //indexer
    {
        get
        {
            if (index >= 0 && index < MAX_EMPLOYEES)
            {
                return employees[index];
            }
            else
            {
                throw new System.IndexOutOfRangeException();
            }
        }
        set
        {
            if (index >= 0 && index < MAX_EMPLOYEES)
            {  
                employees[index] = value;
            }
            else
            {
                throw new System.IndexOutOfRangeException();
            }
        }
    }

    // code for the rest of the class...
}

class TestDepartment
{
    static void Main()
    {
        Department sales = new Department("Sales");

        sales[0] = "Nikki";
        sales[1] = "Becky";

        System.Console.WriteLine("The sales team is {0} and {1}", sales[0], sales[1]);
    }
}
</pre>