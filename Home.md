# Desktop Application with Webservice DAL GUI

## Webservice
Create a webservice project to access the SQL server details.Update the code as follows.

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

2.jpg

** Data Access Layer 
Download the attached source code for the files mentioned in this page.
Add created web reference URL to the data access layer project in the name of WCMSDLL.
Build the WCMSDLL project to fetch the DLL.

** GUI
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