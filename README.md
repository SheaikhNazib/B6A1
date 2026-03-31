2. 
keyof একটি টাইপ অপারেটর যা একটি অবজেক্ট টাইপের সকল প্রপার্টির নামকে ইউনিয়ন টাইপ হিসেবে রিটার্ন করে।

interface User {
  id: number;
  name: string;
  email: string;
}

type UserKeys = keyof User; 

function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Rakib", email: "rakib@email.com" };
console.log(getProperty(user, "name")); 
// console.log(getProperty(user, "age")); 



3. 
Any: সব ধরনের টাইপ গ্রহণ করে, টাইপ চেকিং বাইপাস করে। কম্পাইলার কোনো এরর দেখায় না।
Unknown: any-এর মতো কিন্তু টাইপ চেকিং সাপোর্ট করে। ব্যবহারের আগে টাইপ ভেরিফিকেশন করতে হবে।
never: যে ফাংশন কখনো রিটার্ন করে না (যেমন: infinite loop বা throw error)

