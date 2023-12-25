A database table is accessed via a data object that contains the column data for a row for read or write access and via an access class derived from DBTable, which triggers the actual database operations.

The DBTable class should be an abstract class. To simplify the use of unit tests, it is a normal Java class. However, it should not be instantiated directly. In modern Java you would rather use record classes for the data objects. Since these are also used for JSON data transfer and it is not clear to me how the records work with GSON, normal Java classes are also used here.

## Database structure
The tables are created and updated largely automatically using the DBTable base class. The derived class only needs to pass a text with a markup of the database structure into the super structure.

    protected static final String TABLE_CONFIG = 
    """
    id I G
    name V 100
    pwd V 100
    mail V 100
    flags I
    supervisor I
    administrator I
    lastlogin V 20
    """;

    public UserTable(DBConnect conn, String tableName) {
      super(conn, tableName, TABLE_CONFIG);
      ...

The supported column types are Integer, Long, Boolean and Varchar. When it comes to long columns, it is important to remember that JavaScript does not recognize a long data type. The GSON interface is configured to pass long values ​​as a string. For this reason they are not particularly suitable for calculated values. At the moment they are only used as identifiers that are randomly generated and therefore a 32 bit integer value is not sufficient.

    B Boolean
    I Integer
    L Long
    V Varchar

Each line from the structure definition consists of the name of the table column, the data type and, for Varchar columns, the length. Integer columns can optionally contain a G for “generated column”. This value is then assigned automatically by the database and is not written or changed by the program.

The actual database access takes place at low level via the JDBC interface. The usual functions such as “reading an entry” or “writing an entry” must be implemented in the table class. Since there are very different requirements for the structure of the functions, a uniform interface is not used here. Each class can define arbitrary access functions.

ReadUser is explained below as an example of a read function. Reading takes place either via the user ID or via the user name or email address.

      public UserData readUser(int byId, String byNameOrMail) throws TammError {

There is a UserData object for the User table; this is created by readUser and filled with the read data.

        UserData result = null;

Next, the SELECT statement is prepared to read the entry. For this purpose, the base class provides a pre-formatted list with the column names in the selectNames variable and the name of the database table in tableName. Depending on which parameters are filled in the call, a WHERE clause is then added with the restriction on the ID or the name/email address.

        var cmd = "SELECT " + this.selectNames + " FROM " + tableName + " WHERE ";
        if (byNameOrMail != null) {
          cmd += " name = ? or mail = ?";
        } else {
          cmd += " id = ?";
        }
        logger.debug("SQL: " + cmd);

        try {

For the actual reading process, a prepared statement is created and the parameters are filled with the ID or name/email address.

          try (var stmt = conn.getConnection().prepareStatement(cmd)) {
            if (byNameOrMail == null) {
              stmt.setInt(1, byId);
            } else {
              stmt.setString(1, byNameOrMail);
              stmt.setString(2, byNameOrMail);
            }

The statement is then executed and checked to see if there are any hits. If no entry was found, an exception is thrown.

            var userRows = stmt.executeQuery();
            if (!userRows.next()) {
              logger.info("User not found: " + byId + ", " + byNameOrMail);
              throw new TammError("User not found.");
            }

Filling the UserData object from the column data is done via an outsourced function, as this is also used in other places (e.g. to read a user list).

            result = getData(userRows);
          }

Errors at the SQL level are generally caught and written to the log file. A generic TammError is thrown further down the line because it is not desired to pass internal information into the web interface.

        } catch (SQLException ex) {
          logger.warn("Error writing user data.", ex);
          throw new TammError("Error writing user data.");
        }
        return result;
      }

The getData function creates the UserData object and reads all columns of the hit row and transfers these values ​​to the UserData member variables. This is done manually to avoid the overhead of reflection access. In return, there is a one-time increase in effort required to create the table - but it is manageable.

    private UserData getData(ResultSet userRows) throws SQLException {
      UserData result = new UserData();

      result.id = userRows.getInt(1);
      result.name = userRows.getString(2);
      result.pwd = userRows.getString(3);
      result.mail = userRows.getString(4);
      result.setFlags(userRows.getInt(5));
      result.supervisorId = userRows.getInt(6);
      result.administratorId = userRows.getInt(7);
      result.lastLogin = userRows.getString(8);

      return result;
    }
