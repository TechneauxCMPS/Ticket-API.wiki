# Entities and Fields

#### Session
A Session is a loose coupling of employee data to an authenticated installation of the mobile application. After authentication, a GUID is generated as the PK for a row of the table and the update employee information fields is responsible for populating the fields.

Field | Type | Length | Description | Nullable | Constraints
----- | ---- | ------ | ----------- | -------- | -----------
authKey | String | 36 | The GUID generated after authentication. | No | PK
firstName | String | 32 | First name associated with the session. | Yes | -
lastName | String | 32 | Last name associated with the session. | Yes | -
email | String | 64 | The email associated with the session. | Yes | -
phoneNumber | String | 32 | The phone number associated with the session. | Yes | -
creationTime | DateTime | - | The DateTime of the session creation. | No | -
companyID | String | 64 | The credential set that the session used to authenticate. | No | FK

------------------------------------------------------------------------------

#### Company
A Company is a set of authentication data combined with a company name. These credentials are used during an authentication and are inherently tied to the creation of an instance of the Session entity.

Field | Type | Length | Description | Nullable | Constraints
----- | ---- | ------ | ----------- | -------- | -----------
companyID | String | 64 | The shortened version of the companyName used to login. | No | PK
companyName | String | 64 | The canonical name of a company. | No | Unique
password | String | 16 | The password used for authentication. | No | -

------------------------------------------------------------------------------

#### Ticket
A Ticket is the core data item of the program. It contains all data necessary to describe an issue as well as a relationship to the session which is responsible for establishing the Ticket instance.

Field | Type | Length | Description | Nullable | Constraints
----- | ---- | ------ | ----------- | -------- | -----------
ticketID | Integer | - | A surrogate key for a ticket instance. | No | PK
description | String | 1024 | Description of the issue. | No | -
location | String | 64 | Location/site where the issue is occurring. | Yes | -
photo | BLOB | Unlimited | Image taken by the employee as a base64 encoded string. | Yes | -
creationTime | DateTime | - | The DateTime of the ticket creation. | No | -
authKey | String | 32 | GUID of the Session instance creating the ticket. | No | FK


# ERD
![A sweet diagram.](http://i.imgur.com/iPGPcz0.png)

# SQL Server Create Statements

#### Schema
    CREATE SCHEMA [ticketapi]

#### Authentication Table
	CREATE TABLE [ticketapi].[Authentication](
		[companyID] [varchar](64) NOT NULL,
		[password] [varchar](16) NOT NULL,
		[techneauxTechCompanyID] [int] NOT NULL,
	 CONSTRAINT [PK_TicketAPI_Authentication] PRIMARY KEY CLUSTERED 
	(
		[companyID] ASC
	)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)
	)
	
	GO
	
	SET ANSI_PADDING OFF
	GO
	
	ALTER TABLE [ticketapi].[Authentication]  WITH CHECK ADD  CONSTRAINT [FK_TicketAPI_Authentication_techneauxTechCompanyID_Company_companyID] FOREIGN KEY([	techneauxTechCompanyID])
	REFERENCES [dbo].[Company] ([CompanyID])
	GO
	
	ALTER TABLE [ticketapi].[Authentication] CHECK CONSTRAINT [FK_TicketAPI_Authentication_techneauxTechCompanyID_Company_companyID]
	GO

#### Session Table
	CREATE TABLE [ticketapi].[Session](
		[authKey] [varchar](36) NOT NULL,
		[firstName] [varchar](32) NULL,
		[lastName] [varchar](32) NULL,
		[email] [varchar](64) NULL,
		[phoneNumber] [varchar](32) NULL,
		[creationTime] [datetime] NOT NULL,
		[companyID] [varchar](64) NOT NULL,
	 CONSTRAINT [PrimaryKey_TicketAPI_Session] PRIMARY KEY CLUSTERED 
	(
		[authKey] ASC
	)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)
	)
	
	GO
	
	SET ANSI_PADDING OFF
	GO
	
	ALTER TABLE [ticketapi].[Session] ADD  DEFAULT (getdate()) FOR [creationTime]
	GO
	
	ALTER TABLE [ticketapi].[Session]  WITH CHECK ADD  CONSTRAINT [FK_TicketAPI_Session_companyID_Authentication_companyID] FOREIGN KEY([companyID])
	REFERENCES [ticketapi].[Authentication] ([companyID])
	GO
	
	ALTER TABLE [ticketapi].[Session] CHECK CONSTRAINT [FK_TicketAPI_Session_companyID_Authentication_companyID]
	GO
#### Ticket Table
    CREATE TABLE [ticketapi].[Ticket](
    	[ticketID] [int] IDENTITY(1,1) NOT NULL,
    	[description] [nvarchar](1024) NOT NULL,
    	[location] [nvarchar](64) NULL,
    	[photo] [varbinary](max) NULL,
    	[creationTime] [datetime] NOT NULL,
    	[authKey] [nvarchar](36) NOT NULL,
     CONSTRAINT [PrimaryKey_TicketAPI_Ticket] PRIMARY KEY CLUSTERED 
    (
	[ticketID] ASC
     )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,     ALLOW_PAGE_LOCKS = ON)
     )

    GO
     
    SET ANSI_PADDING OFF
    GO

ALTER TABLE [ticketapi].[Ticket] ADD  DEFAULT (getdate()) FOR [creationTime]
GO

    ALTER TABLE [ticketapi].[Ticket]  WITH CHECK ADD  CONSTRAINT [FK_TicketAPI_Ticket_authKey_Session_authKey]     FOREIGN KEY([authKey])
    REFERENCES [ticketapi].[Session] ([authKey])
    GO

    ALTER TABLE [ticketapi].[Ticket] CHECK CONSTRAINT [FK_TicketAPI_Ticket_authKey_Session_authKey]
    GO