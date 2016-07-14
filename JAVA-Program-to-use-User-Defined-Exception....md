class InvalidMarksException extends Exception<br>
{<br>
<tab>InvalidMarksException(String str)<br>
	{<br>
		super(str);<br>
	}<br>
}<br>
<br>
class Student<br>
{<br>
	int sid;<br>
	int smarks;<br>
	String sname;<br>
<br>
	Student(int sid,String sname,int smarks)<br>
	{<br>
		this.sid=sid;<br>
		this.sname=sname;<br>
		this.smarks=smarks;<br>
	}<br>
<br>
	void yourMarks()<br>
	{<br>
		try{<br>
			System.out.println("Roll No.: "+sid);<br>
			System.out.println("Name    : "+sname);<br>
<br>
			if(smarks<0 || smarks>100)	<br>
			{<br>
				throw new InvalidMarksException("Marks Are Invalid...");<br>
			}<br>
			else<br>
			System.out.println("Mark    : "+smarks);<br>
<br>
		}catch(InvalidMarksException e)<br>
		{<br>
			e.printStackTrace();			<br>
		}<br>
<br>
	}<br>
}<br>
<br><br>

class Test<br>
{<br>
	public static void main(String[] args)<br>
	{<br>
		Student s1=new Student(1,"Harshal Sakare",90);<br>
		s1.yourMarks();<br>
<br>
		System.out.println();<br>
<br>
		Student s2=new Student(2,"Vaibhav Sharma",**101**);<br>
		s2.yourMarks();<br>
	}<br>
}<br>
<br><br><br>




OUTPUT -<br>
<br>
$ javac Test.java<br>
$ java Test<br>
<br>
Roll No.: 1<br>
Name    : Harshal Sakare<br>
Mark    : 90<br>
<br>
Roll No.: 2<br>
Name    : Vaibhav Sharma<br>
**InvalidMarksException: Marks Are Invalid...**<br>
	at Student.yourMarks(Test.java:31)<br>
	at Test.main(Test.java:55)<br>
$ <br>