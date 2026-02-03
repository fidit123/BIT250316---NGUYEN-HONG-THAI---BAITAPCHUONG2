#Bài1

n = int(input("Nhập số từ 1 đến 9: "))

if 1 <= n <= 9:
    print(f"Bảng cửu chương của {n}:")
    for i in range(1, 10):
        print(f"{n} x {i} = {n*i}")
else:
    print("Vui lòng nhập số từ 1 đến 9!")

#Bài2

n = int(input("Nhập số dương: "))

if n < 2:
    print(f"{n} không phải số nguyên tố")
else:
    is_prime = True
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            is_prime = False
            break
    
  if is_prime:
        print(f"{n} là số nguyên tố")
  else:
        print(f"{n} không phải số nguyên tố")


  #Bài3

  n = int(input("Bạn muốn in bao nhiêu số Fibonacci? "))

if n <= 0:
    print("Vui lòng nhập số dương")
elif n == 1:
    print(0)
else:
    a, b = 0, 1
    print(a, end=" ")
    if n >= 2:
        print(b, end=" ")
    
   for i in range(3, n+1):
        a, b = b, a + b
        print(b, end=" ")
   print()  # xuống dòng


   #Bài4

n = input("Nhập số: ").strip()

if not n.isdigit():
    print("Vui lòng nhập số nguyên dương!")
else:
    total = 0
    for digit in n:
        total += int(digit)
    print(f"Tổng các chữ số: {total}")


  #Bài5

s = input("Nhập chuỗi: ")
char = input("Nhập ký tự cần đếm: ")

count = 0
for c in s:
    if c == char:
        count += 1

print(f"Ký tự '{char}' xuất hiện {count} lần")


#Bài6

def giai_thua(n):
    if n == 0 or n == 1:
        return 1
    return n * giai_thua(n - 1)

n = int(input("Nhập số để tính giai thừa: "))
if n < 0:
    print("Không tính giai thừa số âm")
else:
    print(f"{n}! = {giai_thua(n)}")


#Bài7

a = int(input("Nhập số thứ nhất: "))
b = int(input("Nhập số thứ hai: "))

while b != 0:
    a, b = b, a % b

print("Ước chung lớn nhất:", a)


#Bài8

n = input("Nhập số: ").strip()

if not n.isdigit():
    print("Vui lòng nhập số nguyên dương!")
else:
    reversed_num = n[::-1]
    print(f"Số đảo ngược: {reversed_num}")
    # Nếu muốn giữ kiểu số thì: print(int(reversed_num))


  #Bài9


  n = input("Nhập số nguyên dương 5 chữ số: ")

if len(n) != 5 or not n.isdigit():
    print("Vui lòng nhập đúng số có 5 chữ số!")
else:
    max_digit = max(int(d) for d in n)
    print("Chữ số lớn nhất:", max_digit)



  #Bài10


  def tong_den_n(n):
    if n <= 1:
        return n
    return n + tong_den_n(n - 1)

n = int(input("Nhập n: "))
if n < 1:
    print("Vui lòng nhập số nguyên dương")
else:
    print(f"Tổng 1 → {n} = {tong_den_n(n)}")




  #Bài11



diem = float(input("Nhập điểm trung bình: "))

if diem >= 8:
    print("Xếp loại: Giỏi")
elif diem >= 6.5:
    print("Xếp loại: Khá")
elif diem >= 5.0:
    print("Xếp loại: Trung bình")
elif diem >= 0:
    print("Xếp loại: Yếu")
else:
    print("Điểm không hợp lệ")




  #Bài12



n = int(input("Nhập n: "))
tong = 0

for i in range(1, n+1, 2):
    tong += i

print(f"Tổng các số lẻ từ 1 đến {n}: {tong}")



#Bài13


while True:
    matkhau = input("Nhập mật khẩu: ")
    if matkhau == "python123":
        print("Đúng mật khẩu! Đăng nhập thành công.")
        break
    else:
        print("Sai mật khẩu. Thử lại.")



  #Bài14


  n = int(input("Nhập số: "))

if n < 2:
    print(f"{n} không phải số nguyên tố")
else:
    i = 2
    is_prime = True
    while i * i <= n:
        if n % i == 0:
            is_prime = False
            break
        i += 1
    
   if is_prime:
        print(f"{n} là số nguyên tố")
  else:
        print(f"{n} không phải số nguyên tố")



  #Bài15


  n = int(input("Nhập số nguyên dương: "))
tong = 0

while n > 0:
    tong += n % 10
    n = n // 10

print("Tổng các chữ số:", tong)
   
