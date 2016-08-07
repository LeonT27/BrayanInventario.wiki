# Almacenes

## Querys

### CREATE TABLE

```
CREATE TABLE [dbo].[Almacenes](
	[ID_Almacen] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [varchar](50) NOT NULL,
	[Estado] [bit] NOT NULL,
 CONSTRAINT [PK_Almacenes] PRIMARY KEY CLUSTERED 
(
	[ID_Almacen] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO
```

## Stored Procedure

### Select

```
CREATE Procedure [dbo].[SELECT_Almacenes]
AS
BEGIN
SELECT ID_Almacen, Descripcion, CASE WHEN Estado = 0 THEN 'Inactivo' ELSE 'Activo' END AS Estado FROM Almacenes WHERE Estado = 1
END
GO
```

### Delete

```
Create Procedure [dbo].[Elinar_Almacenes]
@IDAlmacenes int
AS
BEGIN
delete from Almacenes where ID_Almacen=@IDAlmacenes
END
GO
```

### Insert

```
Create Procedure [dbo].[Insert_Almancenes]
@Descripcion varchar(50),
@Estado bit
AS
Begin
insert into dbo.Almacenes values (@Descripcion,@Estado)
END
GO
```

### Update

```
CREATE PROCEDURE [dbo].[Modificar_Almacenes]
@IDAlmacenes int,
@Descripcion varchar(50),
@Estado bit
AS
Begin
update dbo.Almacenes set Descripcion=@Descripcion,Estado=@Estado
where ID_Almacen=@IDAlmacenes
END
GO
```