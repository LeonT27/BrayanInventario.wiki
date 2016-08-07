# Transaciones

## Querys

### CREATE TABLE

```
CREATE TABLE [dbo].[Transaciones](
	[ID_Transacion] [int] IDENTITY(1,1) NOT NULL,
	[Tipo_Transacion] [varchar](50) NOT NULL,
	[ID_Articulo] [int] NOT NULL,
	[Fecha] [date] NOT NULL,
	[Cantidad] [int] NOT NULL,
	[Monto] [float] NOT NULL,
 CONSTRAINT [PK_Transaciones] PRIMARY KEY CLUSTERED 
(
	[ID_Transacion] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO

SET ANSI_PADDING OFF
GO
```

### FOREING KEY

```
ALTER TABLE [dbo].[Transaciones]  WITH CHECK ADD  CONSTRAINT [FK_Transaciones_Articulos] FOREIGN KEY([ID_Articulo])
REFERENCES [dbo].[Articulos] ([ID_Articulos])
GO

ALTER TABLE [dbo].[Transaciones] CHECK CONSTRAINT [FK_Transaciones_Articulos]
GO
```

## Stored Procedure

### Select

```
CREATE PROCEDURE [dbo].[SELECT_Transacion]
AS
BEGIN
	SET NOCOUNT ON;

	SELECT t.[ID_Transacion]
      ,t.[Tipo_Transacion]
      ,a.Descripcion AS Articulo
      ,t.[Fecha]
      ,t.[Cantidad]
      ,t.[Monto]
  FROM [dbo].[Transaciones] AS t
  JOIN Articulos AS a
  ON t.ID_Articulo = a.ID_Articulos
END


GO
```

### Delete

```
Create Procedure [dbo].[Elinar_Transaccion]
@ID int
AS
BEGIN
	delete from Transaciones  where ID_Transacion = @ID
END
GO
```

### Insert

```
CREATE Procedure [dbo].[Insert_Transaccion]
@TipoTran varchar(50),
@IDArticulo int,
@Fecha varchar(50),
@Cantidad int
AS
Begin

DECLARE @Costo float
	SELECT @Costo = Costo_Unitario FROM Articulos WHERE ID_Articulos = @IDArticulo
	insert into Transaciones values (@TipoTran,@IDArticulo,@Fecha,@Cantidad,(@Cantidad*@Costo))
END
GO
```

### Update

```
Create Procedure [dbo].[Modificar_Transacion]
@ID int,
@TipoTran varchar(50),
@IDArticulo int,
@Fecha date,
@Cantidad int,
@Monto float
AS
BEGIN
	update Transaciones set Tipo_Transacion = @TipoTran, ID_Articulo = @IDArticulo,
	Fecha=@Fecha, Cantidad=@Cantidad, Monto = @Monto
	where ID_Transacion = @ID
END
GO
```