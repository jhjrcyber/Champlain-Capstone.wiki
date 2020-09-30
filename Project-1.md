# Shor's and Grover's Algorithms Threat to Encryption  
  
## RSA and Hashing  
  
**RSA**  
  
![examplersa](https://github.com/jhjrcyber/Champlain-Capstone/blob/master/RSA.pdf)  
  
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
  
There are other implementation such as padding to ensure that the message you are encrypting is safe from other attacks.  
---  
  
**Hashing**  
  
![Hash](https://github.com/jhjrcyber/Champlain-Capstone/blob/master/Hashing.png)  

It is the process of converting an input of any length into a fixed sized string of text using the mathematical function. This means that any text, no matter how long it is can be converted into an array of number and letters through an algorithm. The message to be hashed is called the input, there is a hash function that turns the input into a Hash Value. There are a multitude different ways to hash such as: SHA, MD5, Tiger. Remember that all hash values are unique as such it is imposible to produce the same hash dispite having the same input but the same message will be the same value. 

## Shor's Algorithm  
  
## Grover's Algorithm  
  
## Action  
  
## Problems  
So I'm no coding expert and most the algorithms go over my head when listening/reading the explantions of why it works with Quantum, as such writing the example Shor's algorithm took more time than expected and I couldn't get a working python version of Grover's Algorithm to use as a demostration. It was also hard for me to find something to "demostrate" as this part of the project I was assigned the algorithm half and how that interacts with how we encrypt data: a big way of doing that would be to write down what I have learned for others to understand. 