# Desktop Application with Webservice DAL GUI

## Webservice
First we have to create a webservice project to access the SQL server details.Update the code as follows.

**Web.config**

`<appSettings>`
     `<add key="OLEDBConnectionString" value="Provider=Microsoft.Jet.OLEDB.4.0;Data Source='|DataDirectory|\config.mdb';"/>`
 </appSettings>

Create **_app_data_** and add the MS Access file (config).

add the below code in service.asmx code behind file.

` string SQLConnectionStringWin;`

`public Service ()`
`    {`
        `//Uncomment the following line if using designed components `
        `//InitializeComponent(); `
    `}`
`[WebMethod]`

`public string WCMSConnection()`
    `{`
        `OleDbConnection Conn = new OleDbConnection(System.Configuration.ConfigurationManager.AppSettings["OLEDBConnectionString"]);`
        `OleDbDataAdapter da = new OleDbDataAdapter("select * from ConStr", Conn);`
        `DataSet ds = new DataSet("Table");`
        `da.Fill(ds, "Table");`
        `foreach (DataRow dr in ds.Tables["Table"].Rows)`
        `{`
            `SQLConnectionStringWin = "Data Source=" + dr["WinServer"].ToString() + ";User Id=" + dr["WinUId"].ToString() + ";Password=" + dr["WinPwd"].ToString() + ";Initial Catalog=" + dr["WinDBName"].ToString() + ";";`
        `}`
        `Conn.Close();`
        `Conn.Dispose();`
        `da.Dispose();`
        `return SQLConnectionStringWin;`
    `}`

Run the application and get the URL of the localhost.
C:\Users\SONY\Desktop\github\2.jpg

## Data Access Layer 
Download the attached source code for the files mentioned in this page.
These source code contains below following functionalities.
* Get Data in ArrayList By using SP.
     This function is used to execute the Stored procedure which returns a single Row
* Get Data in object By using SP.
     This function is used to execute the Stored procedure which returns a single value
* To Populate Combo.
     This function is used for populating Combobox
* To Populate Combo with value
     This function is used to populate combobox with value 
* To Bind Grid.
    This function is used to Bind grid with the dataset
* To Execute Scalar.
    This function is used to return a single value by using Execute Scalar
* To Execute Non Query.
    This Function is used to execute non queries in database like Insert,Delete,Update functions in database 
* To Get Data in Dataset.
    This function is used to fill the data in Dataset 
* To Get Data in Datatable.
    This function is used to fill the data in datable
* GetData in Dataset in a Table.
    This function is used to fill more than one table in the Dataset
* Get Data in Arraylist By using Reader.
    This function is used to get the Details from the database in Array list collections by using Sql Data reader
* To Get Int64 Value.
    This function is used to get a single Int64 value by using Execute reader
* To Get Int32 value only.
    This function is used to get the Single Int32 Value 
* To Get String value.
    This function is used to get a string value from the database
* To Get Decimal Value.
    This function is used to get the decimal value
* To Execute Sp which returns one output value.
    This function is used to execute the Stored procedure which returns a single output value  
* To Execute Sp which returns more than one or more than one output value.
    This function is used to execute Stored Procedure which returns more than one or more than one output value
* To Execute a Sp Without Input parameters which returns one or more than one output value.
    This function is used to execute Stored Procedure which returns one or more than one output value without any input parameters
* To Get a Datable While Executing a Sp.
    This function is used to execute Stored procedure which returns the output value in a datatable
* To Show year.
    This function is used to populate the year
* To Generate a Random Char.
    This Function is used to generate a String of random characters
* To Convert a String to Bytes.
    This function is used to convert the string data into bytes
* To Update Tables in Database.
    This function is used to update tables in the database
* To Calculate a Financial Year.
    This function is used to Display the financial year
* To Convert Numbers to Words.
    This functions are used to convert numbers to words
* Method for Error Log.
    This function is used for the log activity of Error in the Application.It will stores the error log in the Database
       
Add created web reference URL to the data access layer project in the name of WCMSDLL.
Build the WCMSDLL project to fetch the DLL.

## GUI
Download the attached source code for the files mentioned in this page.
Add as reference the DLL of the WCMSDLL library project in the WCMS password decrypt project.

Following method will decrypt the password and display the same in GUI.

` public string decrypt(string todecrypt, string key)`
        `{`
            `TripleDESCryptoServiceProvider objDESCrypto = new TripleDESCryptoServiceProvider();`
            `MD5CryptoServiceProvider objHashMD5 = new MD5CryptoServiceProvider();`
            `byte[] byteHash, byteBuff;`
            `string strTempKey = key;`
            `byteHash = objHashMD5.ComputeHash(ASCIIEncoding.ASCII.GetBytes(strTempKey));`
            `objHashMD5 = null;`
            `objDESCrypto.Key = byteHash;`
            `objDESCrypto.Mode = CipherMode.ECB; //CBC, CFB`
            `byteBuff = Convert.FromBase64String(todecrypt);`
            `string strDecrypted = ASCIIEncoding.ASCII.GetString(objDESCrypto.CreateDecryptor().TransformFinalBlock(byteBuff, 0, byteBuff.Length));`
            `objDESCrypto = null;`
            `return strDecrypted;`
        `}`