# Open Touryo Tutorial (Dynamic Parameterized Query Analytical Tool edition)

November 27th, 2014

## Introduction
### Objective of this document
This tutorial describes how to use the *Dynamic Parameterized Query Analytical Tool* bundled in Open Touryo. By using *Dynamic Parameterized Query Analytical Tool*, the developers can check the error of dynamic parameterized query.

### Scope of this document
Scope of this tutorial is learning how to use the *Dynamic Parameterized Query Analytical Tool*.

### Overview of this document
This tutorial describes, the generation method of dynamic parameterized query using the *Dynamic Parameterized Query Analytical Tool* of Open Touryo and the confirmation method etc. of execution results, in sequence.

As we are pressed for time, some images are only displayed in Japanese.

### Use of copyrights and trademarks of other companies
The company names and product names used in this document are the trademarks or registered trademarks of the respective companies.

### License
This document can use [Creative commons CC BY 2.1 JP license](http://creativecommons.org/licenses/by/2.1/jp/legalcode).

## Table of Contents
[1. Overview of Open Touryo framework](#summary)

[2. Set up the environment](#environment)

[3. Exercises](#exercise)

# <a name="summary"></a>1. Overview of Open Touryo framework
Open Touryo framework is an application framework for .NET. Open Touryo framework targets .NET Framework 4.6 or above and can be used in various applications like C/S (Windows Forms, WPF), Web (ASP.NET) and RIA (Silverlight).

Figure 1-1 shows the class configuration of Open Touryo framework.

<img src="./images/tutorial/DPQ/ClassDiagram.png" width="75%" >

Figure 1-1 Class diagram of Open Touryo framework

Open Touryo dynamic parameterized query function can define dynamic SQL with XML format file.
Also, Open Touryo provides the *Dynamic Parameterized Query Analytical Tool* to generate, check syntax, test the dynamic parameterized query. This tutorial shows the usage method of dynamic parameterized query analytical tool, in sequence.

The *Dynamic Parameterized Query Analytical Tool* is abbreviated to *Analytical Tool* in this tutorial.

# 2. <a name="environment"></a>Set up the environment
The followings are the prerequisites for this tutorial.

- Development environment
    - IDE
        - Visual Studio 2015 (Express Edition is also available)
    - Application framework
        - Open Touryo Template Base for Visual Studio 2015
- Runtime environment
    - Runtime
        - .NET Framework 4.6
    - DB
        - SQL Server Express 2008 R2
- Others
    - OS
        - Windows 7
    - Programming language
        - C#

Install Visual Studio referring to [Microsoft homepage](https://msdn.microsoft.com/en-us/library/e2h7fzkw.aspx) beforehand.

Next, set up Open Touryo Template Base and database.

1. Click [Download ZIP] button on [GitHub](https://github.com/OpenTouryoProject/OpenTouryo) and obtain OpenTouryo.zip. Unzip this zip file and use the root directory as Open Touryo Template Base.

1. Set up Open Touryo Template Base and database according to Readme.md in root folder.

> **Note**
> - Setting up Open Touryo Template Base and the database can also be done with the prompt of the agent repository ([VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)): `.\docs\prompt\検証プロンプト.md の セットアップ > 基本 の Core、Transform を実行して下さい。` (see the [Agent edition](./UserGuide_Agent)).
> - The current version is not for Visual Studio 2015, so the procedures, including the setup, may differ slightly from this tutorial. Please read them accordingly.


# <a name="exercise"></a>3. Exercises
This section describes the usage method of the analytical tool.  
This tutorial does not describe the details of the Open Touryo dynamic parameterized query feature. Refer to the Open Touryo user guide (dynamic parameterized query version) as necessary.

## 3.1 Launch the analytical tool
1. Open `C:\root\programs\C#\Frameworks\DPQuery_Tool\bin\Debug\DPQuery_Tool.exe`.

1. Confirm that the analytical tool is launched.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_1_1.png" width="50%" >

## 3.2 Connect to database
1. Confirm that the *Select Data Provider* drop down list of the analytical tool is set to *SQL Server - sqlClient*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_2_1.png" width="25%" >

1. Input the following connection string in the *Set the Connection String* textbox.

    ```txt
    Data Source=localhost\sqlexpress;Initial Catalog=Northwind;Integrated Security=True;
    ```

1. Click *Connect* button to connect to database.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_2_2.png" width="15%" >

1. Confirm that database connection finished successfully, and *Connect* button get disable, and *Execute Query* button get enable.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_2_3.png" width="50%" >

## 3.3 Create and execute static sql
### 3.3.1 Execute static sql without criteria
1. Input the following sql statement in the textbox in the upper part of analytical tool.

    ```sql
    SELECT * FROM SHIPPERS
    ```

1. Click *Execute Query*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_1.png" width="25%" >

1. Click *OK* in *Execute from TextBox* dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_2.png" width="25%" >

1. Confirm that all records of Shippers table are displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_3.png" width="25%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

### 3.3.2 Execute static sql with criteria
1. To execute query with criteria, edit sql statement in the upper part of analytical tool as follows.

    ```sql
    SELECT * FROM SHIPPERS WHERE SHIPPERID = 1
    ```

1. In the same way to section 3.3.1, click *Execute Query* to execute query. Confirm that the record, that the value of ShipperId is "1", of Shipper table is only displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_2_1.png" width="25%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

### 3.3.3 Execute static sql with parameterized criteria
1. Next, parameterize the sql statement in the upper part of analytical tool as follows. (Analytical tool analyze `/*PARAM* p1, Int32, 1 *PARAM*/`, and set 1 (Int32) to parameter *p1*.)

    ```sql
    SELECT * FROM SHIPPERS WHERE SHIPPERID = @p1
    /*PARAM* p1, Int32, 1 *PARAM*/
    ```

1. Click *Execute Query* and confirm that the record, that the value of ShipperId is "1", of Shipper table is only displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_2_1.png" width="25%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

## 3.4 Create and execute dynamic sql
### 3.4.1 Convert static sql to dynamic sql
In this section, convert static sql with parameterized criteria, created in section 3.3.3, to dynamic sql according to the method of dynamic parameterized query of Open Touryo.

1. Clear the textbox in upper part of analytical tool.

1. Right-click textbox and select *TEMPLATE* in tag list.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_1_1.png" width="25%" >

1. Xml template is inserted in textbox. Edit the query statement as follows.

    ```xml
    <?xml version="1.0"?>
    <ROOT>
        SELECT * FROM SHIPPERS
        <WHERE>
            WHERE
                <IF>SHIPPERID = @p1</IF>
        </WHERE>
        <PARAM>
            p1, Int32, 1
        </PARAM>
    </ROOT>
    ```

    *Note:*  
    As above, dynamic parameterized query of Open Touryo is xml format. And query statement is described in xml tags.
    - Describe the criteria in *WHERE* tag.
    - Use *IF* tag and *ELSE* tag when change the criteria according to situation.
    - Describe the parameter value in *PARAM* tag.

    For more details, refer Open Touryo user guide (Dynamic parameterized query edition).

1. Click *Execute Query*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_1.png" width="25%" >

1. Click *OK* in *Execute from TextBox* dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_1_2.png" width="25%" >

1. Confirm that the record, that the value of ShipperId is "1", of Shipper table is only displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_2_1.png" width="25%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

1. Click *SQL* tab to confirm the executed sql.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_1_3.png" width="25%" >

1. Click *LOG* tab to confirm the execution log.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_1_4.png" width="25%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

### 3.4.2 Add criteria to where phrase
1. Edit the sql statement in textbox in upper part of analytical tool to select Shippers table with ShipperId and CompanyName. (As follows, use `<DIV/>` for the separator of the parameters.)

    ```xml
    <?xml version="1.0"?>
    <ROOT>
        SELECT * FROM SHIPPERS
        <WHERE>
            WHERE
                <IF>SHIPPERID = @p1</IF>
                <IF>AND COMPANYNAME = @p2</IF>
        </WHERE>
        <PARAM>
            p1, Int32, 1<DIV/>
            p2, String, Speedy Express
        </PARAM>
    </ROOT>
    ```

1. Confirm that the record, that the value of ShipperId is "1" and the value of CompanyName is "Speedy Express", of Shipper table is only displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_2_1.png" width="50%" >

1. Click *SQL* tab to confirm the executed sql.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_1.png" width="50%" >

1. Click *LOG* tab to confirm the execution log.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_2.png" width="50%" >

1. Next, comment out the criteria for parameter *p1* to confirm the behavior when the parameter is not set.

    ```xml
    <?xml version="1.0"?>
    <ROOT>
        SELECT * FROM SHIPPERS
        <WHERE>
            WHERE
                <IF>SHIPPERID = @p1</IF>
                <IF>AND COMPANYNAME = @p2</IF>
        </WHERE>
        <PARAM>
            <!--p1, Int32, 1<DIV/>-->
            p2, String, Speedy Express
        </PARAM>
    </ROOT>
    ```

1. Click *Execute Query*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_1.png" width="25%" >

1. Click *SQL* tab to confirm that the criteria contains *CompanyName* only and does not contain *ShipperId*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_3.png" width="25%" >

1. Click *Log* tab to confirm that the criteria does not contain *ShipperId*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_4.png" width="50%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

1. Next, comment out the criteria for parameter *p2*.

    ```xml
    <?xml version="1.0"?>
    <ROOT>
        SELECT * FROM SHIPPERS
        <WHERE>
            WHERE
                <IF>SHIPPERID = @p1</IF>
                <IF>AND COMPANYNAME = @p2</IF>
        </WHERE>
        <PARAM>
            p1, Int32, 1<!--<DIV/>
            p2, String, Speedy Express-->
        </PARAM>
    </ROOT>
    ```

1. Click *Execute Query*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_1.png" width="25%" >

1. Click *SQL* tab to confirm that the criteria contains *ShipperId* only and does not contain *CompanyName*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_5.png" width="50%" >

1. Click *LOG* tab to confirm that the criteria does not contain *CompanyName*.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_2_6.png" width="50%" >

1. Click *Close* to close dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_3_1_4.png" width="50%" >

### 3.4.3 List criteria
This section describes how to select records with *In* clause.

1. Edit the sql statement to select records with *In* clause as follows. (Analytical tool analyze `p1, Int32, 1, 2` and set 1 and 2 (Int32) to parameter *p1*)

    ```xml
    <?xml version="1.0"?>
    <ROOT>
        SELECT * FROM SHIPPERS
        <WHERE>
            WHERE
                <LIST>SHIPPERID IN (@p1)</LIST>
        </WHERE>
        <PARAM>
            p1, Int32, 1, 2
        </PARAM>
    </ROOT>
    ```

1. Click *Execute Query* to confirm that the record, that the value of ShipperId is "1" or "2", of Shipper table is only displayed in result dialog.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_3_1.png" width="50%" >

1. Click *SQL* tab to confirm that the query with *In* clause has been executed.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_3_2.png" width="25%" >

1. Click *LOG* tab to confirm that the query with *In* clause has been executed.

    <img src="./images/tutorial/DPQ/ScreenCapture_3_4_3_3.png" width="50%" >

## 3.5 Use dynamic parameterized query from application
### 3.5.1 Save query file
1. Click *Save* in *Query file* group.

1. Set the properties in *Save* dialog and save query file.

    - Path
        - The path that is set as *the path to the folder contains sql files* in application configuration file.
    - File name
        - GetShippers.xml

    *Note:*  
    In case of using Open Touryo, *the path to the folder contains sql files* is set in Web.config or app.config. For details, refer the Open Touryo user guide (Leader Edition).

    ```xml
    <?xml version="1.0"?>
    <configration>
        <appSettings>
            <add key="SqlTextFilePath" value="the path to the folder contains sql files" />
        </appSettings>
    </configuration>
    ```

### 3.5.2 Call the query file from application
1. Create the application using Open Touryo.

    *Note:*  
    This tutorial does not describe how to create the application using Open Touryo. Refer Open Touryo tutorial (ASP.NET Edition, Two-tier client server application (C#) Edition, etc.).

1. Implement as follows to use saved query file in data access class.

    ```cs
    public DataTable GetShippers()
    {
        // Set query file
        this.SetSqlByFile2("GetShippers.xml");

        // Set parameter (Because of listed parameter, set as ArrayList)
        this.SetParameter("p1", new ArrayList(new int[] { 1, 2 }));

        // Execute query
        DataTable dt = new DataTable();
        this.ExecSelectFill_DT(dt);

        // Return the result of query
        return dt;
    }
    ```

1. Run the application and confirm the behavior.
