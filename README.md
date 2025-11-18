QS.What are some differences between interfaces and types in TypeScript?

<--ANS -->

ইন্টারফেস লিখতে হয় interface দিয়ে আর টাইপ লিখতে হয় type দিয়ে।
ইন্টারফেসকে অন্য ইন্টারফেস থেকে extend করা যায়, টাইপকে intersection (&) করা যায়।
ইন্টারফেসে declaration merging হয়, মানে একই নাম দিয়ে আবার লিখলে আগেরটার সাথে যোগ হয়। টাইপে এটা হয় না।
ইন্টারফেস সাধারণত অবজেক্টের কাঠামো বোঝাতে ব্যবহার হয়। টাইপ দিয়ে অবজেক্ট ছাড়াও ইউনিয়ন, প্রিমিটিভ, ফাংশন টাইপ ইত্যাদি বানানো যায়।

QS.Explain the difference between any, unknown, and never types in TypeScript.

<--ANS-->

(any)

এটা মানে হলো যেকোনো কিছু রাখা যায়।কোনো চেক করবে না।একদম ফ্রি টাইপ, সবকিছুই চলে।

(unknown)

এটাও যেকোনো কিছু রাখতে পারে।কিন্তু ব্যবহার করার আগে চেক করতে হয়।কারণ সরাসরি ব্যবহার করা যায় না।

(never)

এটা মানে হলো এখানে কোনো ভ্যালু আসবেই না।সাধারণত error throw করলে বা কোনো ফাংশন কখনো শেষ না হলে এই টাইপ হয়।মানে একেবারে “কিছুই নেই” টাইপ।

if i simply says in english ...
any = Anything can be stored, no rules.
unknown = Anything can be stored, but it must be checked first.
never = Nothing can be stored, meaning no value will