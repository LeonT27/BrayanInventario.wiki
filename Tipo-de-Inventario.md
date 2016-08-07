# Tipo de Inventario

## Querys

### CREATE TABLE

```
CREATE TABLE [dbo].[Tipos_Inventarios](
	[ID_TipoInventario] [int] IDENTITY(1,1) NOT NULL,
	[Descripcion] [varchar](50) NOT NULL,
	[Cuenta_Contable] [varchar](50) NOT NULL,
	[Estado] [bit] NOT NULL,
 CONSTRAINT [PK_Table_1] PRIMARY KEY CLUSTERED 
(
	[ID_TipoInventario] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO
```

## Stored Procedure

### Select

```
CREATE PROCEDURE [dbo].[SELECT_TipoInventario] 
AS
BEGIN
	SET NOCOUNT ON;

	SELECT ID_TipoInventario, Descripcion, Cuenta_Contable, CASE WHEN Estado = 0 THEN 'Inactivo' ELSE 'Activo' END AS Estado FROM Tipos_Inventarios WHERE Estado = 1
END


GO
```

### Delete

```
Create Procedure [dbo].[Elimar_TipoInventario]
@ID int
AS
BEGIN
	delete from Tipos_Inventarios  where ID_TipoInventario = @ID
END
GO
```

### Insert

```
Create Procedure [dbo].[Insert_TipoInventario]
@Descripcion varchar(50),
@Cuenta_Contable varchar(50),
@Estado bit
AS
Begin
	insert into Tipos_Inventarios values (@Descripcion,@Cuenta_Contable,@Estado)
END


GO
```

### Update

```
Create Procedure [dbo].[Modificar_TipoInventario]
@ID int,
@Descripcion varchar(50),
@Cuenta_Contable varchar(50),
@Estado bit
AS
BEGIN
	update Tipos_Inventarios set Descripcion = @Descripcion, Cuenta_Contable = @Cuenta_Contable,
	Estado=@Estado
	where ID_TipoInventario = @ID
END

GO
```