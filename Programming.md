## I have done some basic programming in JavaScript and C#

### I am pretty good at math and I think it is fun. Programming is pretty similar to math, so I also think it is fun.

### I did a code that could "sum", "subtract" and "multiply" the digits that the user inputs

        {

            Console.WriteLine("Hur många tal vill du att jag summerar, divderar och multipriserar?"); // Prompt
            int antal = Convert.ToInt32(Console.ReadLine()); //Skriver in antal tal

            //deklarerar variabler
            int summa = 0;
            int differans = 0;
            int produkt = 1;
            int input = 0;


            for (int i = 0; i < antal; i++) //loopar så många gånger som antal är
            {
                Console.WriteLine("Skriv tal " + (i + 1)); //Prompt

                input = Convert.ToInt32(Console.ReadLine()); //skriver in en siffra/tal i input

                //Gör beräkningarna
                summa += input;
                differans -= input;
                produkt *= input;
            }

            //Skriver ut alla svar
            Console.WriteLine("Summan av talen är " + summa);

            Console.WriteLine("Differansen av talen är " + differans);

            Console.WriteLine("Produkten av talen är " + produkt);

            Console.ReadKey();
        }
