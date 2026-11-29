# Preface

You might be surprised to find a book in the 21st century about programming in assembly language on DOS. For many people, DOS seemingly disappeared and became irrelevant in the mid-1990s. Fortunately for me, this was not the case. In fact, I regularly used DOS on old computers that my mother's piano students no longer wanted and gave to me. I had an MS-DOS 3.3 manual, floppy disks of both 5.25-inch and 3.5-inch sizes, and software such as WordPerfect and Edlin that you have probably never heard of. I memorized how to write, copy, rename, and delete files without Microsoft Windows or Linux, neither of which I had until the 21st century, when I was 14 years old. It was then I got my first modern laptop, which had Windows 98 and the ability to restart into DOS mode.

As you might expect, I spent more time in DOS than I did on Windows 98. If the laptop's battery had not failed, I probably would have used it much longer than I did. A world of text terminals was my playground, and I was not used to moving a mouse and clicking in a Windows graphical user interface. I used Windows 98 to download DOS games from the internet and to play Castle of the Winds (an obscure Norse mythology game you probably also never heard of).

I tell you all this for context so that you understand why the magic of older computer systems is still with me even as I write this in the year 2025. Just because MS-DOS and Windows 98 are no longer commonly installed on computers does not mean that the old games or programming styles have disappeared, at least not yet. Thanks to emulators like DOSBox and real operating systems like FreeDOS, it is possible to get programs created 40+ years ago to run on computers today even faster than they ran on the original machines they were designed for.

But I wanted to go a step further and write new programs that could run within an emulator and theoretically on a computer made in the 1980s. However, the information is getting harder to find. I want to thank the authors, both dead and alive, who have worked to make sure this information is freely available on the internet. In particular, I would most like to thank Randall Hyde (author of _The Art of Assembly Language_) and Ralf Brown (creator of Ralf Brown's Interrupt List). Without this information, I might have never figured out how to write "Hello World!" in 16-bit DOS assembly language.

Therefore, I encourage anyone brave enough to read this book to consider that I am just a nerd that feared this information would be lost forever unless I passed it on. These geniuses worked hard to help people learn how to accomplish tasks in assembly language for old operating systems that are now only known by those who truly seek to understand how computers work!

#### About the cover

The reason I wanted Alan Turing on the cover of this book was that he represents three significant things the world tends to forget.

First, he was a hero who probably shortened World War II by building a machine to crack the Enigma machine. He likely saved more lives than we will ever know, considering how the Nazis might have won the war without his work.

Second, his mathematical discoveries and writings formed the foundation for modern computers and programming languages. His Turing machine, and the idea of Turing completeness that grew out of it, helped make my book a reality. I appreciate him as a mathematician, aside from his heroic efforts in the war.

Third, despite his achievements, he was treated as a criminal because he was homosexual and was forced to undergo chemical castration. I consider that he was tortured and that the British government drove him to suicide. I think, ironically, he was given the same treatment by his own government as the homosexuals were by Adolf Hitler and the Nazis.

As a transgender person living in a time of great persecution by the United States government against my people, I see Alan Turing as a symbol to remind others not to make the same mistake with me and others of my kind as was made with Alan. We cannot repay him for all the good work he did to make our digital world possible, nor can we give him back his life, which was taken from him far too soon. I hope to meet him in the next life and show him what I have learned about arithmetic because of him.

I dedicate this book to Alan Turing and the many talented people, both living and dead, who have been denied basic human rights and the chance to live to their full potential and use their gifts.

# Introduction

First, let me introduce this book by telling you what I will teach you. By the end of this book, you will have enough information to write any text-based console program in the form of a 16-bit Disk Operating System (DOS) `.com` file.

The `.com` file was a format used by all versions of MS-DOS, even on Windows up to XP. It has no header information and is limited to 64 kilobytes of memory. Rather than viewing the limitation as a weakness, I view it as a strength because it forces me to be a better programmer and squeeze the most out of every byte.

## Required knowledge

To get the most out of this book, some background on the binary and hexadecimal numeral systems is going to be helpful, but this is not strictly required because I will be providing functions you can use in your code that will convert between decimal (base 10), binary (base 2), and hexadecimal (base 16).

However, I would say that experience in at least one programming language is necessary for an understanding of terminology such as "arrays," "pointers," "addresses," "integers," "floating point," and so on. I recommend the C programming language as a start. C++ is also a good starting language, but it tends to abstract details away that directly apply to assembly language, which is the lowest level a human can go for understanding a computer.

## Understanding low level

__Low level__ is a term that confuses people. People think something high level is better than low level. In simple terms, humans consider themselves superior to machines and therefore think themselves higher or more important because of their abstract thought.

A computer thinks only in terms of numbers. A computer may not understand "high-level" abstractions such as love, religion, philosophy, but that is not its job. A computer must add, subtract, multiply, and divide. These are the four arithmetic operations that many humans struggle with.

Therefore, I ask you, between a human and a computer, who is really low level or high level? In the age of artificial intelligence taking over human jobs and beating humans at chess, we would all do well to take this question seriously.

I wrote this book because I think like a machine, and I hope to help others think this way. It is the best way to learn programming and control your computer. You can then go back to your favorite programming language with a greater understanding of why things work as they do.

## Why DOS?

DOS is not at all like Windows or Linux, because it comes from an older time when people were expected to read manuals, and even video games often came in the form of source code published in books. Therefore, I have decided to devote this book to DOS, made famous by MS-DOS, Microsoft's version, which people remember from the '80s and '90s. Later on, I plan to write a book on programming on Linux using similar but modern methods.

## Online example programs

Although you can retype every example program from this book and try to run it in your DOS emulator, I also provide the examples as downloads from my GitHub repository for teaching assembly.

`https://github.com/chastitywhiterose/Assembly/tree/main/
fasm/dos/AAA-DOS-book-examples`

My samples are free and under the "GNU General Public License v3.0" because my intention is to make assembly language easy to learn for everyone without any restrictions. My hope is that others find the joy of programming in DOS, no matter whether they learn it from me or whether they learn it from someone else who may have picked up a few things from me.

