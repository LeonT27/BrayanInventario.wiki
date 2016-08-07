# Articulos

## Querys

### CREATE TABLE

`CREATE TABLE [dbo].[Articulos]\(`  
       [ID_Articulos] [int] IDENTITY(1,1) NOT NULL,  
	`[Descripcion] [varchar]\(50) NOT NULL,`  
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
GO`