# 1. Find the Maximum of Three Numbers

```js
function maxOfThree(a, b, c){
    let max;
    if(a >= b && b >= c){
        max = {a}
    } else if (b >= a && b >= c){
        max = {b}
    } else {
        max = {c}
    }
    return max
}

console.log(maxOfThree(4, 7, 2))
```

---

# 2. Check if a Number is Positive, Negative, or Zero

```js
function checkPositiveOrNegative(num = 0){
    if(num > 0){
        return 'Positive'
    } else if(num < 0){
        return 'Negative'
    }
    return 'Zero'
}
```

---

# 3. Calculate Electricity Bill

```js
function calculateElectricityBill(units){
    let total =0
    if(units <= 100){
        total = units*5
    } else if(units <= 200){
        total = (100 * 5) + (units - 100) * 7
    } else if(units <= 300){
        total = (100 * 5) + (100 * 7) + (units - 200) * 10
    } else {
        total = (100 * 5) + (100 * 7) + (100 * 10) + (units - 300) * 12
    }

    return total
}

console.log(calculateElectricityBill(250))
```

---

# 4. Check if a Character is a Vowel or Consonant

```js
// Brute force solution
function checkVowel(char = ''){
    const charLowerCase = char.toLowerCase()
    if(charLowerCase === 'a' ||
        charLowerCase === 'e' ||
        charLowerCase === 'i' ||
        charLowerCase === 'o' ||
        charLowerCase === 'u') {
            return 'Vowel'
        } else if(/[a-z]/.test(charLowerCase)){
            return 'Consonant'
        }
        return 'Not a valid alphabet'
}
// Optimized solutin 4
function checkVowels(char = '0'){
    if('aeiou'.includes(char.toLowerCase()) && char !== ''){
        return 'Vowel'
    } else if(/[a-z]/.test(charLowerCase)){
       return 'Consonant'
    }
    return 'Not a valid alphabet'
}
```

---

# 5. Check if a Year is a Leap Year

```js
//  Solution 5 Brute force
function isLeapYear(year){
    if(year % 400 === 0){
        return true
    } else if(year % 100 === 0) {
        return false
    } else if(year % 4 === 0) {
        return true
    }
    return false
}

// Optimized solution
function isLeapYear(year){
    if(year % 400 === 0 || (year % 4 === 0 && year % 100 !== 0)){
        return true
    }
    return false
}
```
