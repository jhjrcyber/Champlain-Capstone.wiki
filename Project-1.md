# Shor's and Grover's Algorithms Threat to Encryption  
  
## RSA and Hashing  
  
![examplersa](https://github.com/jhjrcyber/Champlain-Capstone/blob/master/RSA.png)  
  
**RSA**  
Is one of the most common, if not the most used form of encryption used to secure data. RSA encryption is by generating two different keys. A private and a public key, simplied version of how RSA works is demostrated in the image above. This key generation is done by using prime numbers on a colossal scale there are a few other intricacies to the encrpytion of these keys. To give more information RSA Generates in the following way:  
> 1. Two distintive prime numbers (represented by _d_ and _b_).  
    * These numbers will/should be randomly chosen and be different lengths to make factoring them harder for attackers.  
    * Both intergers _d_ and _b_ should ideally be kept secret or the encoding is a mute point    
>  2. Compute N = db
    * N is the key interger that both keys (public and private) will be based off of. 
    * N will eventually become part of the public key
>  3. Use the Carmichael's totient function
    * I will come clean and say I do not know how to express the equation of this function so please follow this: [Carmichael's Function](https://brilliant.org/wiki/carmichaels-lambda-function/) to understand more
>  4. Generate the rest of the public key  
>  5. Generate the remaining Private Key
>  
  
There are other implementation such as padding to ensure that the message you are encrypting is safe from other attacks.  
  
---  
  
![Hash](https://github.com/jhjrcyber/Champlain-Capstone/blob/master/Hashing.png)  
  
**Hashing**  
It is the process of converting an input of any length into a fixed sized string of text using the mathematical function. This means that any text, no matter how long it is can be converted into an array of number and letters through an algorithm. The message to be hashed is called the input, there is a hash function that turns the input into a Hash Value. There are a multitude different ways to hash such as: SHA, MD5, Tiger. Remember that all hash values are unique as such it is imposible to produce the same hash dispite having the same input but the same message will be the same value. 

## Shor's Algorithm  
  
This is a quantum algorithm for integer factorisation in polynomial time. Simply put given an odd integer N it will find it’s prime factors. The algorithm consists of 2 parts: 
  * Classical part which reduces the factorisation to a problem of finding the period of the function. This is done classically using a normal computer.
  * Quantum part which uses a quantum computer to find the period using the Quantum Fourier Transform.
  
For the algorithm the steps are as follows:  

1. Pick a random number A  
    * _Note:_ A should be less than N  
  
2. Computer the **G**reatest **C**ommon **D**ivisor (GCD) of A and N

3. If the GCD Does NOT Equal 1 then we found a factor of N

4. If not then we run the quantum circuit that uses a Quantum Fourier Transform to find the period  

5. If the period is odd then go back to step 1  
    * If r is odd OR a^(r/2) = 1 mod N go back to step 1

6. Otherwise we have found the factors of N  
  
**Using The Algorithm by Hand:**  
Randomly choose a number LESS THAN 15: a=2  
GCD (2,15) = 1  
Period of 2^x mod 15 = 4  
2^2 - 1 = 3, GCD(3, 15) = 3  
2^2 + 1 = 5, GCD(5, 15) = 5  
15 = 3 * 5  

**Using Code to Implementation:**  
[Example of Working Shor's in Python](https://github.com/jhjrcyber/Champlain-Capstone/blob/master/shor.py)  
  * _Note:_ Be careful of how big a number you use EX: using 80 digits will take some time. Classic Computer arent really ment to solve this quickly.  
    
## Grover's Algorithm  
  
## Action  
  
## Problems  
So I'm no coding expert and most the algorithms go over my head when listening/reading the explantions of why it works with Quantum, as such writing the example Shor's algorithm took more time than expected and I couldn't get a working python version of Grover's Algorithm to use as a demostration. It was also hard for me to find something to "demostrate" as this part of the project I was assigned the algorithm half and how that interacts with how we encrypt data: a big way of doing that would be to write down what I have learned for others to understand. 