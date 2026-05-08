Pick আর Omit TypeScript এর utility type, যেগুলো বড় interface থেকে ছোট “slice” বানাতে সাহায্য করে, কোনো কোড রিপিট না করে।

Pick দিয়ে শুধু দরকারি field গুলো নেওয়া হয়
Omit দিয়ে অপ্রয়োজনীয় field বাদ দেওয়া হয়

এভাবে বারবার একই interface লিখতে হয় না, এক জায়গার পরিবর্তনেই সব জায়গায় আপডেট হয়ে যায়।

ফলে কোড কম রিপিট হয়, maintain করা সহজ হয় এবং DRY (Don’t Repeat Yourself) বজায় থাকে।
