Wszystkie adnotacje i ich opis znajdziecie [tutaj](http://www.entityframeworktutorial.net/code-first/dataannotation-in-code-first.aspx).

***
O tych adnotacjach wspominaliśmy na zajęciach:

```c#
public class Model
{
   //Klucz główny (może być wiele oznaczonych tak pól - wtedy jest złożony klucz 
   [Key]
   // Autoinkrementujący się 
   [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
   public int Indeks{ get; set; }

   //Pole Wymagane
   [Required]
   public string LastName { get; set; }

   //Ogranicza długość pola
   [MaxLength(24)]
   public string FirstName { get; set; }

   //Będzie kluczem obcym
   [ForeignKey("AddressID")]
   public Address Address {get; set;}

   // Timestamp - może być tylko jeden w danej tabeli!!
   [Timestamp]
   public byte[] TStamp { get; set; }

   //Chcemy konkretny typ w bazie i konkretnie nazywające się kolumny?
   [Column("NickName"), Order = 3, TypeName="Varchar(20)"]

   //Nie będzie go w bazie danych
   [NotMapped]
   public string FullName => FirstName + " " + LastName 
}
```

Przykład klucza głównego złożonego:
```C#
public class PrawoJazdy{

   [Key, Column(Order = 1)]
   public int Numer { get; set; }
   [Key, Column(Order = 2)]
   public string Panstwo { get; set; }
   public DateTime Wydane { get; set; }
   public DateTime Wygasa { get; set; }
}
```