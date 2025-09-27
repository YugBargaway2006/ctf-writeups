# [The Insider] - [OSINT]

## Introduction / Context

I came across this challenge during the CTF and it immediately caught my attention because of first, being a OSINT problem and the hint provided. At first, I wasn't sure where to start, but I decided to explore the support members page, their github and discord account.

---

## Problem Description  

![Insider-1](./assets/insider1.png)

- *Files Provided:* No Files   
- *Challenge Description:* Someone from our support team has leaked some confidential information. Can you find out who?

---

## Exploration / Approach
I started by first looking into the support members page and look for their name and socials.  

![Support-Members](./assets/support.png)

Then I started looking at their github and other socials for the confidential info but wasn't able to find their github IDs directly. For the github ID, I went to their discord accounts. 

I look into the discord account of NoobHacker and examined his github top to down, but can't find any recent commits. Then, I looked into NoobMaster. In his discord account info, the flag was written :>

![noobmaster_1337](./assets/noobmaster.png)

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Explored Support Section of the scriptCTF webpage
https://play.scriptsorcerers.xyz/support

# Step 2: Check discord profile of NoobMaster
discord noobmaster_1337

# Step 3: See the flag in account description
Look into account description

```

### FLAG
scriptCTF{1ts_0bv10u5ly_j0hn_d03_aka_n00bm4573r}




# [The Insider - 2] - [OSINT]

## Introduction / Context

I came across this challenge during the CTF and it immediately caught my attention because of first, being a OSINT problem and that I had already solved Insider-1 and this problem is somewhat its extension. At first, I wasn't sure where to start looking for github of noobmaster_1337, but I decided to explore google and find his github.

---

## Problem Description  

![Insider-2](./assets/insider2.png)

- *Files Provided:* No Files   
- *Challenge Description:* You found out the insider, but can you find what they leaked on GitHub and put it to use? Continue where you left off...

---

## Exploration / Approach
I started by first looking into the socials of noobmaster_1337. (You will understand the hint of 1337 in Index Problem of this CTF). I tried looking for all github accounts starting by noobmaster, but either, no recent commints or activity, or no relation to CTF.

Then I started looking at his discord account desciption once more.

![noobmaster_1337](./assets/noobmaster.png)

I suddenly saw that, flag is not the only thing that is written. There are a lot of spaces. If you scroll down a bit, you will find a link to scriptCTF webpage and noobmaster github, which I was looking for.

![noobmaster_1337](./assets/noobmaster_desc.png)

On looking to the github ID, I found there are some recents activites in a github repository.

![github_activity](./assets/commits.png)

On looking into scriptsorcerers-cred, I find cred.txt which contains "scriptCTF2026:scriptCTF2026" which looked some kind of ID password.

Now, remembered the another link that was there in the discord description. After visiting the link, I found JohnDoe account, which need to get signed in to get access. I have the ID-Password, I tried it and........ BINGO, Flag displayed.

![Login_John_Doe](./assets/login.png)


---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Explored discord description of the noobmaster_1337
https://play.scriptsorcerers.xyz/support

# Step 2: Scroll it to get a link and github account.
https://play.scriptsorcerers.xyz/users/340
https://github.com/NoobMaster9999

# Step 3: Go to the github and see recent commits.
Look into repository NoobMaster9999/scriptsorcerers-creds

# Step 4: Look into the file cred.txt
Obtain the text scriptCTF2026:scriptCTF2026 from the file.

# Step 5: Open the another link that you got.
Open the link 
Click on arrow icon below John Doe to view sign in page.

# Step 6: Sign in to John Doe Account
Feed Username: scriptCTF2026
And  Password: scriptCTF2026

... Flag will be displayed.

```

### FLAG
scriptCTF{scriptCTF_2026_leaked?!!}




# [The Insider - 3] - [OSINT]

## Introduction / Context

I came across this challenge during the CTF and it immediately caught my attention because of first, being a OSINT problem and that I had already solved Insider-2 and this problem is somewhat its extension. At first, I wasn't sure where to start looking because, I need to start where Insider-2 ended.

---

## Problem Description  

![Insider-3](./assets/insider3.png)

- *Files Provided:* No Files   
- *Challenge Description:* It's a tradition at this point. Continue where you left off...

---

## Exploration / Approach
I started by first looking into the final website where I found the flag for Insider-2. Then I started peeking into the developers options to see the html code of the website to see if there is flag written or something which may help.

While looking into the div boxes, I noticed something strange. The HTML is considering a part of the website in the div box, where nothing is written which is a strange thing and a clue.

![Hidden-Button](./assets/developers.png)

The hidden button anchored to a github repository which contained a folder named OSINT. On looking into it, I got a folder for hint of Insider - 4 and another folder named leaked. 

![noobmaster_1337](./assets/leaked.png)

In the leaked folder, there was a Readme file which contained the flag.

On the course of writing this writeup, I thought of another solution to get the flag of Insider - 3, without the need of solving Insider - 2. After Insider - 1, when we have the noobmaster_1337 github, we can check his activity and can easily find this repository as noobmaster_1337 is the one who committed on this repository too. 
This satisfies the fact that Insider-3 is solved by more person than Insider-2.

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Explored HTML code of webpage
http://2026.scriptsorcerers.xyz/
Look into the developers option and expand the html code.

# Step 2: Find the hidden anchor tag
Look into the code to find the hidden github link.

# Step 3: Peek into the github repository
Open the OSINT folder, then leaked, there you see a readme file.

# Step 4: Open the readme file
Open the readme file and... BINGO, You got the flag

```

### FLAG
scriptCTF{2026_fl4g_f0und_1n_2025}





# [Off by One] - [Forensics]

## Introduction / Context

I came across this challenge during the CTF and it caught my attention because of having just a image as file. At first, I wasn't sure where to start looking because, it was just an image and not sure what to do with it.

---

## Problem Description  

![Insider-3](./assets/offbyone.png)

- *Files Provided:* hidden.png   
- *Challenge Description:* i hid a qr inside a qr

---

## Exploration / Approach
I started by looking into the image. First I downloaded the hidden.png which contained a QR code, which on scanning leads to false youtube video, which seems to have no hint. 

![Download_Hidden_QR](./assets/download_hidden.png)

![Given_QR_Code](./assets/qr.png)

The questions says, "off by one", which seems to be hint. The dimension of image is 963 x 964. This difference of 1 creates a suspicion. So, I started looking the image as a panda dataframe, which is of dimension 963 x 964 x 3, where 3 shows the 3 color channels. As soon as I printed the dataframe, I found something suspicious.

![Image_dataframe](./assets/qr_dataframe.png)

The image only contains black and white pixels, so for three channels, all of them should be same which is true for majority of the pixels but not for 1st column of blue channel pixels. ...Aha... Gotcha!!

![First_Row_Blue_Channel](./assets/blue_channel.png)

Then, I extracted the blue channel pixels, extracted the first column and represented all off by one values to 1 and others as 0. Thus we obtained the dataframe of 963 values of 1's and 0's. 

Now, This dataframe is to be converted to square matrix to get a QR code, but how to? 963 is not a perfect square. 
I saw that, the obtained dataframe started from 1 (white pixel), but contains 0 (black pixel) at the end. So, I removed all the ending 0's pixels and found the size of new dataframe to be 841, which is a square of 29.

![Reshaped_Matrix](./assets/onezeros.png)

Now, I reshaped the dataframe as 29 x 29 and quickly noticed that it resembles to a qr code. I plotted the matrix using matplotlib and thus obtained the hidden QR code.

![hidden_qr](./assets/hiddenqr.png)


On scanning the QR code, I got the flag.

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Download the hidden.png
wget https://storage.googleapis.com/scriptctf_challenges/Forensics/OffByOne/hidden.png


# Step 2: Check if it is really  a png file
exiftool hidden.png


# Step 3: Open the QR as a panda dataframe
from PIL import Image
import pandas as pd

img = Image.open('hidden.png').convert('RGB')
pixels = list(img.getdata())

width, height = img.size
pixels_2d = [pixels[i * width:(i + 1) * width] for i in range(height)]

df = pd.DataFrame(pixels_2d)
print(df)


# Step 4: Extract the first column blue channel
first_row = df.iloc[0]
bvfr = first_row.apply(lambda rgb: rgb[2])
print(bvfr)


# Step 5: Modify the dataframe to 0's and 1's
transformed = [abs(255 - x) for x in bvfr]
print(transformed)


# Step 6: Remove the padded sequence of 0's
data = transformed

while data and data[-1] == 0:
    data.pop()

print(data)


# Step 7: Reshape to square matrix
data_trimmed = data[:29*29]
matrix = np.array(data_trimmed).reshape(29, 29)
print(matrix)


# Step 8: Plot using matplotlib
import matplotlib.pyplot as plt

plt.imshow(matrix, cmap='gray', interpolation='nearest')
plt.axis('off')  # hide axes
plt.show()

```

### FLAG
scriptCTF{qrqrqrc0d3s}




# [Enchant] - [Misc]

## Introduction / Context

I came across this challenge during the CTF and it caught my attention because of being a minecraft related question.

---

## Problem Description  

![Enchant](./assets/enchant.png)

- *Files Provided:* enc.txt   
- *Challenge Description:* I was playing minecraft, and found this strange enchantment on the enchantment table. Can you figure out what it is? Wrap the flag in scriptCTF{}

---

## Exploration / Approach
I started by looking into the enc.txt file. First I downloaded the enc.txt file. 

![Download_enc](./assets/download_enc.png)

First, I took its metadata to check if something is written in it as comment. There are no suspicious activites in it. 

![exif_enc](./assets/exif_enc.png)

Then, I look into the file. Suddenly I remembered the random text written while I do enchantment in minecraft. Thus, I found this is a text written in that format and need to decipher it for the flag.

![enc_text](./assets/enc_text.png)

I copied the text and went to a website that converts this minecraft enchantment table text to english. 

![enc_decode](./assets/enc_decode.png)

Thus, I found the string, wrapped it in scriptCTF{} and...  BINGO, I got the flag

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Download the enc.txt file 
wget https://storage.googleapis.com/scriptctf-wave2-randomchars1337/Misc/Enchant/enc.txt


# Step 2: Check metadata of enc.txt
exiftool enc.txt


# Step 3: Peek into the enc.txt file
Open the enc.txt file and verify if a minecraft language text is written


# Step 4: Open web based converter
https://lingojam.com/EnchantingTable%28Minecraft%29
Convert the text and get the text.


# Step 5: Wrap it in a wrapper
Wrap the found text in scriptCTF{}

```

### FLAG
scriptCTF{Minecraftisfun}




# [Mod] - [Crypto]

## Introduction / Context

I came across this challenge during the CTF and it caught my attention because of being a simple modulus code in the server side given as chall.py.

---

## Problem Description  

![Mod](./assets/mod.png)

- *Files Provided:* chall.py  
- *Challenge Description:* Just a simple modulo challenge

---

## Exploration / Approach
I started by looking into the chall.py file. First I downloaded the chall.py file. 

![Download_mod](./assets/download_mod.png)

First, I took into the code of chall.py to understand how server respond to different inputs. Then, I created a false flag.txt so to simulate if server can open the flag.txt.

![file_mod](./assets/mod_files.png)

By having some interaction with the server, I clearly understood that, server performs the following:

1. Generate a random number, rand.
2. We input a number of choice, num.
3. Server returns, num % rand
4. Enter the guess
5. If guess == rand, we get the flag.

![Server_Code](./assets/mod_server.png)

Now, I have only one choice using mod operator to get random number. Then, suddenly something clicked in my mind. If I give -1 as my number for the mod operator, -1 % (any_number) is equal to n - 1. Thus, I obtained the random number.

![Server_interaction](./assets/mod_interaction.png)

I then gave server the input of the guess number and... BINGO, I got the flag.

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Download the chall.py file 
wget https://storage.googleapis.com/scriptctf-wave2-randomchars1337/Crypto/Mod/chall.py


# Step 2: Create a false flag.txt to verify if local server can open flag.txt
touch flag.txt
echo "flag_here" > flag.txt
# (No need if directly interacting with server)


# Step 3: Start the server instance, Change 10310 accordingly
nc play.scriptsorcerers.xyz 10310


# Step 4: Interact with the server and get the flag
Enter -1
Enter (returned_val) + 1

```

### FLAG
scriptCTF{-1_f0r_7h3_w1n_4a3f7db1_93f18288f237}



# [Secure-Server-2] - [Crypto]

## Introduction / Context

I came across this challenge during the CTF and it caught my attention because I had already solved Secure-Server and then had a decent idea how they are giving out data and decrypt and get the keys.

---

## Problem Description  

![Mod](./assets/secure-server-2.png)

- *Files Provided:* files.zip  
- *Challenge Description:* This time, the server is even more secure, but did it actually receive the secret? Simple brute-force won't work!

---

## Exploration / Approach
I started by looking into the files.zip file and extracted all other files inside. It contained the following files:

![Download_mod](./assets/download_secure.png)

1. Capture.pcap which contained all the packets info which are transmitted to and from the client system.
2. johndoe.py contained a reference code which the client used to encrypt data, ofcourse with false keys.
3. server.py contained a reference code which the client used to encrypt data, alse with false keys.

![Unzip_files](./assets/unzip-secure.png)

First, I took the Capture.pcap file to get know what packets are transmitted and received by the client using wireshark.

![file_mod](./assets/wireshark.png)

I, then, pin-pointed those packets where encrypted data is sending by the client and received by the client and saved them in txt file. Using the text file, I found the following data:

1. John encrypted text: 19574ac010cc9866e733adc616065e6c019d85dd0b46e5c2190c31209fc57727
2. Server + John encrypted text: 0239bcea627d0ff4285a9e114b660ec0e97f65042a8ad209c35a091319541837

3. Server encrypted text: 4b3d1613610143db984be05ef6f37b31790ad420d28e562ad105c7992882ff34


Next up, I started looking at the johndoe.py to look for how client is encrypting the data. Basically, It takes key1, key2 and message and then, encrypt the message first by key1 and then by key2. For decryption, it first decipher by key2 and then by key1 to get the message. 

![Client_code](./assets/client_secure.png)

Similarly, Server takes the message encrypted by key1 and key2 and then, encrypt it by key3 and then by key4 and return to client. For decipher, it takes message and then decipher it by key4 and then by key3.

![Server_code](./assets/server_secure.png)

All the keys used here are of 2 Bytes, thus for each key, there are 65535 keys. 

First, I am trying to find the keys of server using Meet in the Middle attack. For the server, I considered plain_text as John Encrypted Text and cipher_text as John+Server Encrypted text.

``` bash

from Crypto.Cipher import AES
from collections import defaultdict
import binascii
import os

plain_hex = "4b3d1613610143db984be05ef6f37b31790ad420d28e562ad105c7992882ff34"
cipher_hex = "0239bcea627d0ff4285a9e114b660ec0e97f65042a8ad209c35a091319541837"

plain = bytes.fromhex(plain_hex)
cipher = bytes.fromhex(cipher_hex)

ciphers = []

final_keys = []
for key in range(65536):
    key = key.to_bytes(2, 'big') 
    if len(key) != 2: continue 
    final_keys.append(bin(key[0])[2:].zfill(8)+bin(key[1])[2:].zfill(8))


for i in range(len(final_keys)):
    cph = AES.new(final_keys[i].encode(), mode=AES.MODE_ECB)
    enc = cph.encrypt(plain).hex()    

    ciphers.append(enc)


deciphers = []


final_keys = []
for key in range(65536):
    key = key.to_bytes(2, 'big') 
    if len(key) != 2: continue 
    final_keys.append(bin(key[0])[2:].zfill(8)+bin(key[1])[2:].zfill(8))


for i in range(len(final_keys)):
    cph = AES.new(final_keys[i].encode(), mode=AES.MODE_ECB)
    enc = cph.decrypt(cipher).hex()    

    deciphers.append(enc)

# print(deciphers)



common = set(ciphers) & set(deciphers)

if common:
    print("Common elements found:")
    for item in common:
        print(item)
else:
    print("No common elements.")


```

The above code does the following:

1. Cipher the plain_text with all the possible 65535 keys and store in a list.
2. Decipher the cipher_text will all the possible 65535 keys and store in a list.
3. Compare both the list and find for common element, let that be half_text.

So, Plain_text -> half_text -> Cipher_text

Thus, I obtained the half_text for server.
half_text = 8c806a349630c33035b630d40ed6f0b73e6e883405ff750c9ae900a2dc674406

```bash

from Crypto.Cipher import AES
from collections import defaultdict
import binascii
import os

plain_hex = "19574ac010cc9866e733adc616065e6c019d85dd0b46e5c2190c31209fc57727"
cipher_hex = "0239bcea627d0ff4285a9e114b660ec0e97f65042a8ad209c35a091319541837"

plain = bytes.fromhex(plain_hex)
cipher = bytes.fromhex(cipher_hex)

ciphers = []

final_keys = []
for key in range(65536):
    key = key.to_bytes(2, 'big')  
    if len(key) != 2: continue 
    final_keys.append(bin(key[0])[2:].zfill(8)+bin(key[1])[2:].zfill(8))


for i in range(len(final_keys)):
    cph = AES.new(final_keys[i].encode(), mode=AES.MODE_ECB)
    enc = cph.encrypt(plain).hex()   

    if enc == '8c806a349630c33035b630d40ed6f0b73e6e883405ff750c9ae900a2dc674406':
        ciphers.append(final_keys[i]) 

    # ciphers.append(enc)
    
print(ciphers)


deciphers = []


final_keys = []
for key in range(65536):
    key = key.to_bytes(2, 'big') 
    if len(key) != 2: continue
    final_keys.append(bin(key[0])[2:].zfill(8)+bin(key[1])[2:].zfill(8))


for i in range(len(final_keys)):
    cph = AES.new(final_keys[i].encode(), mode=AES.MODE_ECB)
    enc = cph.decrypt(cipher).hex()   

    if enc == '8c806a349630c33035b630d40ed6f0b73e6e883405ff750c9ae900a2dc674406':
        deciphers.append(final_keys[i])  


print(deciphers)

```

And, the keys, key3 = 'f8' , key = 'd}'.

Similarly, I obtained for the client, johndoe.py

Plain_text = 4b3d1613610143db984be05ef6f37b31790ad420d28e562ad105c7992882ff34

half_text = eafed3c7cfe77f9243c6367859bffd73c0d255ddcb8858f2aaaa884dacf1e626

cipher_text = 0239bcea627d0ff4285a9e114b660ec0e97f65042a8ad209c35a091319541837

key1 = e4

key2 = b3

Now, I decipher the john_enc.txt with john keys and obtained the message, 

message = scriptCTF{s3cr37_m3ss4g3_1337!_7

Thus, Merged them accordingly to get the final flag as
scriptCTF{msgk1k2k3k4}

... BINGO :>

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Download the files.zip file 
wget https://storage.googleapis.com/scriptctf-wave2-randomchars1337/Crypto/Secure-Server-2/files.zip


# Step 2: Extract the files.zip
unzip files.zip


# Step 3: Open capture.pcap and analyse packets.
wireshark capture.pcap

# Step 4: Obtain the cipher texts
Save data as txt file from wireshark packets and obtain cipher text at different levels

# Step 5. Find the half_text for server
Using above attached code, find half_text for server, using meet in the middle attack

# Step 6: Find Keys for server
Find keys for server.

# Step 7: Find half_text for client
Repeat for client to get half_text

# Step 8: Find key for client
Get hold of keys of client

# Step 9: Decipher the text at client end.
Decipher client message using John Doe function.

```

### FLAG
scriptCTF{s3cr37_m3ss4g3_1337!_7b4e3f8d}




# [Plastic_shield] - [rev]

## Introduction / Context

I came across this challenge during the CTF and it doesn't caught my attention because of being a reverse engineering problem. My first impressions to the problem is to operate using dogbolt or gdb. Let's see what works.

---

## Problem Description  

![Plastic_shield](./assets/plastic_shield.png)

- *Files Provided:* plastic-shield 
- *Challenge Description:* OPSec is useless unless you do it correctly.
- *Hint 1:* The algorithm implementation itself is not the problem, I would look elsewhere.


---

## Exploration / Approach
I started by looking into the plastic-shield file by downloading it and putting it in dogbolt. 

![Download_plastic](./assets/download_plstic.png)

First, I look into the dogbolt code, but I find nothing but a long algorithm implementation, which I am not able to understand completely. I tried searching if the algorithm opens flag.txt anywhere so that I may locate it, but I find nothing.

![file_mod](./assets/decompile_plastic.png)

Then, I started looking into the file using strings command. There, I found a key, which as far as I can understand, is a hashed value of the password, which the program is checking with. It may be possible that, we have to input the password and then the program will give us the flag.

![Strings](./assets/strings_hint.png)

So, now I am looking for which encryption algorithm is used for the encryption and in which mode. I looked the binary file in gdb and looked for the functions in it. I found some references of AES encryption in CES mode and some blake2b function, which when I looked in the internet, is some sort of function which derive keys from byte value. 

![AES](./assets/aes_hint.png)

![blake](./assets/blake_hint.png)

So, I get to the internet looking for code snippets, where I can utilise the two information I gathered. The code used to decipher the hex code is mentioned.

``` Bash

from Crypto.Cipher import AES
from binascii import unhexlify

from hashlib import blake2b

def derive_key_iv(byte_value):
    h = blake2b(bytes([byte_value]), digest_size=64).digest()
    key = h[:32]
    iv = h[32:48]
    return key, iv


ciphertext_hex = "713d7f2c0f502f485a8af0c284bd3f1e7b03d27204a616a8340beaae23f130edf65401c1f99fe99f63486a385ccea217" 
ciphertext = unhexlify(ciphertext_hex)

for i in range(65535):
    key, iv = derive_key_iv(i)
    cipher = AES.new(key, AES.MODE_CBC, iv)
    plaintext = cipher.decrypt(ciphertext)

    # check for valid PKCS#7 padding
    pad_len = plaintext[-1]
    if 1 <= pad_len <= 16 and plaintext.endswith(bytes([pad_len]) * pad_len):
        try:
            print(f"[{i:02x}] Found valid padding:")
            print(plaintext[:-pad_len].decode(errors='ignore'))
        except Exception:
            continue


```

I looked for 65535 values, hinted from the secure-server-2 question. Unfortunately, or fortunately, the code terminated with an error.

![error_plastic](./assets/error_plastic.png)

When I looked deeply into the error, I found that, before error may come, flag is already found by the script and printed. I tried running the code many time, until I saw the scriptCTF{} flag.

And, ... finally, ... B1N60, I have the flag.

---

## Technical Steps / Solution

Complete Step to get the flag:

```bash
# Step 1: Download the plastic-shield file 
wget https://storage.googleapis.com/scriptctf_challenges/Rev/Plastic-Shield/plastic-shield


# Step 2: Use dogbolt to decompile the file
https://dogbolt.org/


# Step 3: Use string command to find the hex code
strings plastic-shield 


# Step 4: Use gdb to look into what functions do the binary file have.
gdb ./platic-shield
b main
run
info functions


# Step 5: Decipher using decrypt function in AES.
Decipher the hex found using decode function attached as code snippet.

```

### FLAG
scriptCTF{20_cau541i71e5_d3f3n5es_d0wn}



