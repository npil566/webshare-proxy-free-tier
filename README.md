# Webshare proxy miễn phí: 10 proxy, 1GB/tháng, không cần thẻ — cách nhận, cách dùng trên trình duyệt, curl, Python, Android và giới hạn thật (kèm bảng giá)

Webshare tặng 10 proxy miễn phí, 1GB băng thông mỗi tháng, chạy được cả HTTP lẫn SOCKS5, không hỏi thẻ tín dụng và không có ngày hết hạn. Đó là nội dung trên trang trợ giúp chính thức của Webshare, không phải bản dùng thử vài ngày rồi tự động trừ tiền. Phần còn lại của bài này là những việc bạn cần làm: nhận 10 proxy trong 5 bước, gắn chúng vào trình duyệt, curl, Python hay điện thoại Android, và xác định chỗ gói miễn phí bắt đầu chững lại để biết lúc nào đáng bỏ tiền.

## Đọc nhanh trước khi đăng ký

> Chỉ cần kiểm tra xem mấy IP này có chạy được trên trang bạn nhắm tới hay không? Gói miễn phí trả lời được câu đó, không mất đồng nào. Đã cần chạy số lượng lớn, hoặc bị chặn vì dải datacenter? Proxy Server 100 IP giá $2,99/tháng là bậc tiếp theo.

👉 [Nhận 10 proxy miễn phí, không cần thẻ tín dụng](https://www.webshare.io/features/free-proxy?referral_code=ojw9i0sq22m8)

## Webshare bán những gói nào và giá bao nhiêu

Webshare có ba dòng sản phẩm, tính tiền theo hai cách: datacenter và static residential tính theo số proxy, rotating residential tính theo GB. Bảng dưới đây là giá đọc từ trang giá của Webshare tháng 11/2026.

| Gói | Cấu hình khởi điểm | Giá khởi điểm | Băng thông | Nhận proxy |
| --- | --- | --- | --- | --- |
| Miễn phí | 10 proxy datacenter dùng chung | $0 | 1 GB/tháng | [Nhận ngay](https://www.webshare.io/features/free-proxy?referral_code=ojw9i0sq22m8) |
| Proxy Server (datacenter) | 100 proxy dùng chung | $2,99/tháng | 250 GB, nâng theo chính sách sử dụng hợp lý | [Xem gói](https://www.webshare.io/proxy-server?referral_code=ojw9i0sq22m8) |
| Static Residential (ISP) | 20 proxy | $6/tháng (~$0,30/proxy) | 250 GB | [Xem giá](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Rotating Residential | 1 GB | $3,50/GB | theo số GB đặt mua | [Xem giá](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |

Vài con số ở đầu bên kia của mỗi dãy, để bạn biết mình đang mua theo bậc thang:

- Proxy Server lên tới 60.000 proxy, giá giảm còn $0,0179/proxy.
- Static Residential lên tới 10.000 proxy, $0,225/proxy.
- Rotating Residential lên tới 3.000 GB, $1,40/GB.
- Thanh toán theo năm rẻ hơn khoảng 30% so với theo tháng. Đổi gói giữa tháng thì chỉ trả phần chênh lệch.
- Ngoài mức dùng chung còn có private (chia sẻ với 1–2 người) và dedicated (riêng bạn). Dedicated datacenter 20 IP khoảng $26,60/tháng, dedicated static residential 20 IP khoảng $42/tháng; đây là mức giá Webshare công bố trên trang chủ và có thể đã điều chỉnh, nên đối chiếu lại trước khi thanh toán.
- Hoàn tiền: trong vòng 2 ngày kể từ lần thanh toán đầu, với lượng dùng dưới 1 GB ở Proxy Server hoặc Static Residential, dưới 0,1 GB ở rotating residential, và dưới 1.000 proxy. Điều kiện này rất chặt, đừng mua gói lớn rồi tính chuyện dùng thử hai tuần.

## Gói miễn phí được đúng những gì

| Thông số | Giá trị |
| --- | --- |
| Số proxy | 10 |
| Băng thông | 1 GB/tháng |
| Giao thức | HTTP và SOCKS5 |
| Loại IP | Datacenter dùng chung |
| IP residential | Không có |
| Thẻ tín dụng | Không cần |
| Thời hạn | Không hết hạn |

10 proxy này là IP datacenter dùng chung, không phải IP residential. Chúng cũng không phải một endpoint xoay vòng: bạn nhận 10 cặp IP:port riêng lẻ và phải tự phân tải. Chuyện này quan trọng vì rất nhiều hướng dẫn trên mạng viết như thể gói miễn phí có sẵn cơ chế xoay IP.

Một chi tiết nằm trong trang trợ giúp mà hầu như bài nào cũng bỏ qua: 10 proxy miễn phí không thuộc bất kỳ gói trả phí nào. Nâng cấp lên gói trả phí nghĩa là bạn nhận một bể IP khác, còn 10 IP miễn phí vẫn đứng riêng ở đó. Đừng tính chuyện cộng dồn 10 IP miễn phí vào 100 IP của gói Proxy Server.

## Nhận proxy trong 5 bước

1. Đăng ký tài khoản bằng email và mật khẩu trên trang Webshare.
2. Mở hộp thư, bấm liên kết xác minh để kích hoạt tài khoản.
3. Chọn gói miễn phí. Bước này không hỏi thông tin thẻ.
4. Vào bảng điều khiển, mở trang proxy list: 10 proxy đã nằm sẵn trong danh sách.
5. Xem đồng hồ đo băng thông. 1 GB bắt đầu tính từ 0 và quay vòng theo chu kỳ tháng.

👉 [Mở trang đăng ký Webshare và vào proxy list](https://www.webshare.io/features/free-proxy?referral_code=ojw9i0sq22m8)

## Hai kiểu xác thực, chọn theo kiểu máy bạn chạy

Trong trang proxy list có hai lựa chọn, và nó ảnh hưởng trực tiếp tới cách bạn viết code.

**Tên người dùng và mật khẩu.** Thông tin xác thực đi kèm trong từng request, nên proxy chạy được từ bất kỳ máy nào: laptop, một hàm serverless, một CI runner. IP nguồn thay đổi liên tục vẫn không sao. Đây là kiểu mặc định nên chọn khi bạn không kiểm soát được IP ra.

**Uỷ quyền theo IP.** Bạn đưa địa chỉ IP ra của server vào danh sách trắng, và code không cần chứa mật khẩu nữa. Gọn hơn và bớt lộ thông tin hơn cho VPS có IP cố định. IP ra thay đổi là cách này mất tác dụng ngay.

Danh sách proxy xuất được ở ba định dạng thường dùng: `username:password`, chỉ IP, hoặc `IP:port:username:password`. Ngoài ra có endpoint API nếu bạn muốn lấy danh sách bằng code thay vì tải file mỗi lần.

## Gắn proxy vào trình duyệt, curl và Python

**Trình duyệt.** Cách nhanh nhất là extension Chrome của Webshare, cài xong là thấy danh sách proxy ngay trong extension. Không muốn cài gì thì điền tay IP, port, tài khoản vào phần cài đặt proxy của hệ điều hành. Cách này đủ để kiểm tra một trang có chặn dải datacenter hay không.

**curl.** Một dòng, thay bốn chỗ giữ chỗ bằng thông tin trong proxy list:


curl --proxy http://USERNAME:PASSWORD@PROXY_IP:PORT https://httpbin.dev/anything


**Python requests.** Đặt proxy cho cả http và https, nếu chỉ đặt một cái thì requests vẫn đi thẳng ở chiều còn lại:

python
import requests

proxies = {
    "http": "http://USERNAME:PASSWORD@PROXY_IP:PORT",
    "https": "http://USERNAME:PASSWORD@PROXY_IP:PORT",
}

r = requests.get("https://httpbin.dev/anything", proxies=proxies, timeout=20)
print(r.json()["origin"])


Muốn đi qua SOCKS5 thay vì HTTP thì cài thêm gói `requests[socks]` bằng `pip install "requests[socks]"` và đổi scheme thành `socks5://`. Cổng và thông tin đăng nhập giữ nguyên.

Vì bạn có 10 IP rời, muốn rải request thì tự viết vòng lặp trong code, mỗi lần lấy một phần tử trong danh sách. Không có endpoint tổng để đẩy tất cả request qua và để Webshare tự xoay.

## Android: hai đường khác nhau, đừng lẫn

**Đường thứ nhất, qua Wi-Fi.** Vào Cài đặt → Wi-Fi → chạm vào tên mạng đang kết nối → Cài đặt nâng cao → Proxy → Thủ công, rồi điền hostname và port lấy từ proxy list. Cách này chỉ đưa lưu lượng trình duyệt qua proxy; ứng dụng khác vẫn đi mạng thường. Một số máy cho thêm danh sách miễn trừ để những trang tin cậy không phải đi qua proxy.

**Đường thứ hai, toàn bộ ứng dụng.** Cài Super Proxy. Ứng dụng tạo một VPN cục bộ ngay trên máy và đẩy toàn bộ lưu lượng qua proxy HTTP hoặc SOCKS5, không cần root. Trong ứng dụng bạn đặt tên profile, chọn giao thức (HTTP, HTTP + TLS, SOCKS5, SOCKS5 + TLS), điền server và port, chọn kiểu xác thực (None nếu bạn dùng uỷ quyền theo IP, hoặc tài khoản/mật khẩu), và để DNS ở mức Proxy cho kín. Bật lên là mọi ứng dụng trong máy đi qua proxy, kể cả mail và game.

Kiểm tra đã chạy hay chưa: mở một trang kiểm tra IP như IPinfo. Thấy địa chỉ của proxy là đúng; vẫn ra IP của máy bạn thì hostname hoặc port điền sai, hoặc proxy chưa được bật.

## Gói miễn phí dừng ở đâu

Đây là phần quyết định xem bạn có cần trả tiền hay không, nên đọc kỹ.

**1 GB/tháng hết nhanh hơn bạn tưởng.** Một trang nhiều ảnh, một lần kéo API trả về dữ liệu lớn, hay bất cứ việc gì ở quy mô vài nghìn request đều đốt gần hết. Hết là dừng, chờ chu kỳ sau. Chính trang trợ giúp của Webshare cũng ghi rõ gói miễn phí giới hạn 1 GB/tháng.

**Chỉ có 10 IP.** Đủ để thử và làm việc nhẹ. Với việc cần trông giống nhiều khách truy cập khác nhau thì 10 IP là quá mỏng, và bạn phải tự xoay vòng thủ công.

**IP datacenter dùng chung bị trang khó tính chặn.** Các trang có cơ chế nhận diện bot gắt gao gắn cờ dải datacenter rất nhanh. Webshare cũng thừa nhận trên trang trợ giúp: vì proxy được chia sẻ với nhiều người dùng, chúng có thể bị một số trang chặn.

**Bể chung dễ ăn 429.** Bạn dùng chung IP với những người dùng miễn phí khác. Dội request mạnh vào một mục tiêu dễ nhận về lỗi giới hạn tốc độ, và đây thường là bức tường đầu tiên bạn gặp, trước cả chuyện bị chặn hẳn.

**Không có IP residential.** Nếu trang đích chỉ tin địa chỉ ISP thật, gói miễn phí không giúp được gì. Residential là sản phẩm trả phí.

**Lựa chọn vị trí bị hạn chế.** Webshare không công bố gói miễn phí phủ bao nhiêu quốc gia, nên đừng lên kế hoạch dựa trên một quốc gia cụ thể. Cứ mở proxy list trong bảng điều khiển xem thực tế có gì.

Cách nhìn thẳng thắn nhất về gói này: nó là bãi thử để trả lời câu hỏi "mấy IP này có chạy được trên trang của tôi không" trước khi mất tiền. Nó không phải môi trường chạy thật. Một gói miễn phí có IP xác thực của riêng bạn vẫn hơn hẳn việc đi nhặt danh sách proxy công khai, vốn chậm, chập chờn và thường không an toàn.

## Khi nào nên trả tiền, và trả cho gói nào

Mốc so sánh lấy từ chính Webshare: Proxy Server khởi điểm 100 IP với $2,99/tháng. Đó là bước nhảy nhỏ, không cần cam kết dài.

- **Hết 1 GB và trang đích dễ tính:** lên Proxy Server. Cùng loại datacenter nhưng nhiều IP và nhiều băng thông hơn hẳn.
- **Bị chặn trên trang khó:** chuyển sang rotating residential, $3,50/GB, giảm còn $1,40/GB khi mua khối lượng lớn. Dòng này có hơn 80 triệu IP ở 195 quốc gia, lọc được theo quốc gia, bang, thành phố, mã ZIP và ASN.
- **Cần một IP giữ nguyên qua phiên dài, trông như ISP thật:** static residential, từ 20 proxy với $6/tháng.
- **Cần bể IP sạch, không chia sẻ uy tín với ai:** chọn mức dedicated.

Điểm cần lưu ý trước khi bấm mua: giá theo bậc thang nghĩa là bạn mua gói tròn, không mua lẻ. Cần khoảng 30 GB residential thì gói 25 GB không đủ, bạn phải lấy gói 50 GB và trả tiền cho phần không dùng, trừ khi Webshare cho cộng dồn dung lượng (trang của họ không nói rõ điều này).

👉 [Xem gói Proxy Server 100 IP, $2,99/tháng](https://www.webshare.io/proxy-server?referral_code=ojw9i0sq22m8)

## Câu hỏi thường gặp

**Proxy miễn phí có hết hạn không?**
Không. Webshare ghi rõ 10 proxy miễn phí không có ngày hết hạn, dùng bao lâu cũng được, miễn là tài khoản còn.

**Có cần thẻ tín dụng để đăng ký không?**
Không. Chỉ cần email và mật khẩu. Đây là lý do gói này phù hợp để thử trước khi quyết định mua.

**10 proxy miễn phí có phải IP residential không?**
Không. Chúng là proxy datacenter dùng chung. Muốn IP residential phải mua gói rotating residential hoặc static residential.

**Có endpoint xoay vòng trong gói miễn phí không?**
Bạn nhận 10 cặp IP:port riêng lẻ, không phải một endpoint xoay. Webshare có endpoint backbone xoay vòng ở một số gói trả phí, nhưng đừng mặc định gói miễn phí có.

**Dùng trên Android được không?**
Được, theo hai cách: sửa proxy trong phần cài đặt Wi-Fi (chỉ trình duyệt đi qua proxy) hoặc dùng ứng dụng tạo VPN cục bộ như Super Proxy (mọi ứng dụng đi qua proxy, không cần root).

**Dùng cho công việc cào dữ liệu có được không?**
Webshare định vị sản phẩm cho công việc B2B hợp pháp trên dữ liệu công khai. Tự giới hạn tốc độ, tôn trọng robots.txt và điều khoản của từng trang là trách nhiệm của bạn. Đây không phải tư vấn pháp lý.

## Chọn theo tình huống của bạn

Đang viết script và chỉ cần biết proxy có vượt được trang đích không: dùng gói miễn phí, đừng trả đồng nào, 10 IP và 1 GB đủ cho vài buổi thử.

Đã có việc chạy đều và 1 GB không đủ một ngày: lên Proxy Server 100 IP với $2,99/tháng, rẻ hơn nhiều so với thời gian bạn ngồi chờ chu kỳ mới.

Trang đích chặn dải datacenter: nhảy thẳng lên rotating residential, đừng cố vá gói datacenter bằng cách đổi IP liên tục.

Trước khi thanh toán, mở trang giá xem lại hai thứ: cấu hình và băng thông của gói bạn định mua, và điều kiện hoàn tiền hiện hành. Webshare có điều chỉnh gói và giá theo thời gian, còn con số trong bài này là bản đọc tháng 11/2026.

👉 [Bắt đầu bằng 10 proxy miễn phí rồi tự kiểm tra trên trang đích của bạn](https://www.webshare.io/features/free-proxy?referral_code=ojw9i0sq22m8)
