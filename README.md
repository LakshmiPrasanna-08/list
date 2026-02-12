a ={"abba","bbaa","abbaba","bbaabb"}
    print("Stirng palindromes are:")
    for spelling in a:
      if spelling == spelling[::-1]:
          print(spelling)
