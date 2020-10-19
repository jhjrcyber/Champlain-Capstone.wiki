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
  
  Another quantum algorithm that is used to search an usorted database with an _N_th amount of entries. Normally to do an unsorted database search it would take a Classical Computer O(N), time but Grover's takes O(√N) which is substantially faster. To have this in practice there a few steps to follow:  
1. Initialize the system to the state |s\ranglele = \frac{1}{\sqrt{N}} \sum_x |x\ranglele  
2. Perform the following "Grover iteration" r(N) times. The function r(N) is described below.  
     a. Apply the operator Uω  
     b. Apply the operator Us = 2∣s⟩le⟨les∣ − I.  
3. Perform the measurement Ω. The measurement result will be λω with probability approaching 1 for N>>1. From λω, ω may be obtained.  
  This is hard to demonstrate as I the person documenting this struggles with its application. However, it is easier to visualize the use of this algorithm by using an example. If you are to shuffle a deck of playing cards one could find a specific card and it's location in the deck. A classic computer goes by one by one in a linear seach. Grover is more like skimming the cards in the same process to find your answer.  
  
## Correlation and Action  
  Now that a basic idea is established of the concept of how we encode and two quantum alogrithms we must understand how they fit together. In real life data isnt just locked up once, something like RSA with the exchange of keys are normally hashed into smaller segments to further protect. However using these two algorithms it is indeed possible to weak/break these encryptions. RSA uses prime numbers which Shor's Algorithm is optimized to solve. Though a quantum computer would need equal part physical quibits to decrypt which could be in the realm of 1 million, the most we have today is around 100.  
  Grover fits in with it's ability to gauge the potential state of your system. This would mean in a quantum theory that using it's superposition it could test multiple inputs simultaneously in rapid progress to find or guess you having a certain item and it increases its odds with every run.  
  
  What does this mean in the short term: well to the average Joe absolutly nothing, the ability to do this is still years away and worrying about this could lead to unneeded action. To those using RSA activily this does have an effect on you: you're data might be secure now but what about 10 years from now, it wouldn't be too hard and decrypt that. What I suggest is looking for an alternative encryption method. You have to find one that is quantum resistant as:  
* [[BB84]]  
* Lattice Based Encryption  
* RLWE  
_Note:_ Stuff like AES is still a valid choice as it is harder to crack. However Elliptic Curves are not and in some cases even proven to be worse agaisnt a quantum attack. 
## Problems  
So I'm no coding expert and most the algorithms go over my head when listening/reading the explantions of why it works with Quantum, as such writing the example Shor's algorithm took more time than expected and I couldn't get a working python version of Grover's Algorithm to use as a demostration. It was also hard for me to find something to "demostrate" as this part of the project I was assigned the algorithm half and how that interacts with how we encrypt data: a big way of doing that would be to write down what I have learned for others to understand. 