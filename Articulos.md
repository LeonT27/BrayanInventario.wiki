# Articulos

## Querys

### CREATE TABLE

```
CREATE TABLE [dbo].[Articulos]\(  
    [ID_Articulos] [int] IDENTITY(1,1) NOT NULL,  
	[Descripcion] [varchar]\(50) NOT NULL,  
	[Existencias] [int] NOT NULL,  
	[ID_TipoInventario] [int] NOT NULL,  
	[Costo_Unitario] [float] NOT NULL,  
	[Estado] [bit] NOT NULL,  
 CONSTRAINT [PK_Articulos] PRIMARY KEY CLUSTERED  
(  
	[ID_Articulos] ASC  
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)   ON [PRIMARY]  
) ON [PRIMARY]  
  
GO  
  
SET ANSI_PADDING OFF  
GO
```

### FOREING KEY

```
ALTER TABLE [dbo].[Articulos]  WITH CHECK ADD  CONSTRAINT [FK_Articulos_Tipos_Inventarios] FOREIGN KEY([ID_TipoInventario])
REFERENCES [dbo].[Tipos_Inventarios] ([ID_TipoInventario])
GO

ALTER TABLE [dbo].[Articulos] CHECK CONSTRAINT [FK_Articulos_Tipos_Inventarios]
GO
```

## Stored Procedure

### Select

```
CREATE PROCEDURE [dbo].[SELECT_Articulos]
AS
BEGIN
	SET NOCOUNT ON;
	SELECT a.ID_Articulos, a.Descripcion, a.Existencias, t.Descripcion AS Tipo_Inventario, a.Costo_Unitario, CASE WHEN a.Estado = 0 THEN 'Inactivo' ELSE 'Activo' END AS Estado  
  FROM Articulos AS a
  JOIN Tipos_Inventarios AS t
  ON a.ID_TipoInventario = t.ID_TipoInventario
  WHERE a.Estado = 1
END

GO
```

### Delete

```
Create Procedure [dbo].[ELinar_Articulos]
	@ID int
	AS
	BEGIN
	delete from Articulos where ID_Articulos=@ID
	END
GO
```

## Insert

```
Create Procedure [dbo].[Insert_Articulos]
	@Descripcion varchar(50),
	@Existencias int,
	@ID_TipoInventario int,
	@Costo_Unitario float,
	@Estado bit
	AS
	BEGIN
	insert into Articulos values (@Descripcion,@Existencias,@ID_TipoInventario,@Costo_Unitario,@Estado)
	END
GO
```

## Update

```
Create Procedure [dbo].[Modificar_Articulos]
	@ID int,
	@Descripcion varchar(50),
	@Existencias int,
	@ID_TipoInventario int,
	@Costo_Unitario float,
	@Estado bit
	AS
	BEGIN
	update Articulos set Descripcion=@Descripcion,Existencias=@Existencias, 
	ID_TipoInventario=@ID_TipoInventario,Costo_Unitario=@Costo_Unitario
	where ID_Articulos=@ID
	END
GO
```