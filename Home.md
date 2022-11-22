# O que é a Astromedia?
Astromedia é uma aplicação web que atua como uma rede social voltada para admiradores de astronomia, permitindo que os mesmos troquem informações quanto ao tema através de postagens e comentários em fóruns.

# Entidades e Atributos
* Astro
```
public int Id
public string Nome
public string Curiosidades
public List<string> MarcosHistoricos
public string Foto
public string FotoBackground
public List<string> Fotos
public List<Usuario> Usuarios
public List<Postagem> Postagens
```
* Comentario
```
public int Id
public string Texto
public DateTime DataComentario
public Usuario Usuario
public Postagem Postagem
public List<Like> Likes
```
* Denuncia 
```
public int Id
public int Id
public Usuario Usuario
public Postagem Postagem
public Comentario Comentario
public string Conteudo
public bool Respondida
```
* Like
```
public int Id
public Comentario Comentario
public Postagem Postagem
public Usuario Usuario
```
* LogEdicao
```
public int Id
public string UsuarioId
public Usuario Usuario
public int AstroId
public Astro Astro
public int PostagemId
public Postagem Postagem
public string TextoAntigo
public string ImagemAntiga
public DateTime DataEdicao
```
* Postagem
```
public int Id
public string Texto
public string Imagem
public DateTime DataPostagem
public Usuario Usuario
public Astro Astro
public List<Comentario> Comentarios
public List<Like> Likes
```
* Usuario
```
public virtual TKey Id
public virtual string UserName
public virtual bool TwoFactorEnabled
public virtual string SecurityStamp
public virtual System.Collections.Generic.ICollection<TUserRole> Roles
public virtual bool PhoneNumberConfirmed
public virtual string PhoneNumber
public virtual string PasswordHash
public virtual string NormalizedUserName
public virtual string NormalizedEmail
public virtual System.Collections.Generic.ICollection<TUserLogin> Logins
public virtual DateTimeOffset? LockoutEnd
public virtual bool LockoutEnabled
public virtual bool EmailConfirmed
public virtual string Email
public virtual string ConcurrencyStamp
public virtual System.Collections.Generic.ICollection<TUserClaim> Claims
public virtual int AccessFailedCount
public string FotoPerfil
public string FotoBackground
public DateTime DataNascimento
public List<Postagem> Postagens
public List<Astro> Astros
public bool isAdmin
public string Bio
public List<Like> Likes
public List<Denuncia> Denuncias
public List<Comentario> Comentarios
```




