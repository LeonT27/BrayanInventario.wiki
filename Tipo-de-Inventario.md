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