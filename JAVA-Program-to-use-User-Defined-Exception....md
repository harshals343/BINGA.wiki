class InvalidMarksException extends Exception
{
	InvalidMarksException(String str)
	{
		super(str);
	}

}

class Student
{
	int sid;
	int smarks;
	String sname;

	Student(int sid,String sname,int smarks)
	{
		this.sid=sid;
		this.sname=sname;
		this.smarks=smarks;
	}

	void yourMarks()
	{
		try{
			System.out.println("Roll No.: "+sid);
			System.out.println("Name    : "+sname);

			if(smarks<0 || smarks>100)	
			{
				throw new InvalidMarksException("Marks Are Invalid...");
			}
			else
			System.out.println("Mark    : "+smarks);

		}catch(InvalidMarksException e)
		{
			e.printStackTrace();			
		}

	}
}


class Test
{
	public static void main(String[] args)
	{
		Student s1=new Student(1,"Harshal Sakare",90);
		s1.yourMarks();

		System.out.println();

		Student s2=new Student(2,"Vaibhav Sharma",101);
		s2.yourMarks();
	}
}



/* OUTPUT -

$ javac Test.java
$ java Test

Roll No.: 1
Name    : Harshal Sakare
Mark    : 90

Roll No.: 2
Name    : Vaibhav Sharma
**InvalidMarksException: Marks Are Invalid...**   // InvalidMarksException is User-defined...
	at Student.yourMarks(Test.java:31)
	at Test.main(Test.java:55)
$ 

*/
