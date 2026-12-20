# Spam Sender Blocklist

**[Türkçe](#türkçe) · [English](#english)**

---

## Türkçe

Kurumsal e-posta altyapımıza gelen spam ve kimlik avı (phishing) iletilerinden derlenmiş gönderici listeleri. Amaç, aynı göndericilerle uğraşan diğer sistem yöneticilerinin bu listeleri kendi filtrelerinde kullanabilmesi.

### Dosyalar

| Dosya | İçerik |
|---|---|
| [`domains.txt`](domains.txt) | Spam gönderen domainler (satır başına bir domain) |
| [`emails.txt`](emails.txt) | Spam gönderen e-posta adresleri (satır başına bir adres) |
| [`disposable-domains.txt`](disposable-domains.txt) | Geçici / tek kullanımlık e-posta sağlayıcı domainleri (kayıt ve form doğrulamasında reddetmek için). Liste 2020'de derlendi; bazı domainler artık çalışmıyor olabilir. Hâlâ MX kaydı olanları görmek için: `ruby tools/mxlookup.rb` |
| [`review-legit-domains.txt`](review-legit-domains.txt) | Spam iletilerde gönderici olarak görülen ama **meşru** olan domainler (ör. sosyal ağlar, büyük e-posta sağlayıcıları, resmî kurumlar). Büyük olasılıkla taklit edilmiş ya da kötüye kullanılmış adreslerdir. **Doğrudan engellemeyin.** Yalnızca bilgi için tutulur. |

Dosyalarda yorum ya da başlık satırı yok. Hepsi küçük harfe çevrilmiş, tekrar eden kayıtlar ayıklanmış ve alfabetik sıralanmış durumda. Bu yüzden doğrudan içe aktarılabilir.

### Kullanım

Ham dosya adresleri:

```
https://raw.githubusercontent.com/mrzcn/spam-sender-blocklist/main/domains.txt
https://raw.githubusercontent.com/mrzcn/spam-sender-blocklist/main/emails.txt
```

**Postfix** (`check_sender_access`):

```bash
awk '{print $0" REJECT"}' domains.txt emails.txt > /etc/postfix/sender_access
postmap /etc/postfix/sender_access
# main.cf: smtpd_sender_restrictions = check_sender_access hash:/etc/postfix/sender_access
```

**SpamAssassin** (4.x; eski sürümlerde `blacklist_from`):

```bash
sed 's/^/blocklist_from *@/' domains.txt > local-blocklist.cf
sed 's/^/blocklist_from /' emails.txt >> local-blocklist.cf
```

**Microsoft 365, Google Workspace, Zoho Mail ve benzerleri:** Listeleri yönetim panelindeki "engellenen gönderenler / engellenen domainler" özelliğine aktarın. Liste uzunluğuyla ilgili sınırlar hizmete ve pakete göre değişir.

### Önemli uyarılar

- Gönderici adresleri kolayca **taklit edilebilir (spoofing)**. Listedeki bir adres ya da domain, gerçek sahibinin haberi olmadan kötüye kullanılmış olabilir.
- Listeler olduğu gibi (as-is), hiçbir garanti verilmeden sunulur. Kendi ortamınızda uygulamadan önce gözden geçirin. Yanlış engellemelerden kullanıcı sorumludur.
- Listede bir **e-posta adresi**, **domain** ya da **şirket** yanlışlıkla yer alıyorsa veya kaydının kaldırılmasını istiyorsanız lütfen bir [Issue açın](../../issues/new). Talepler incelenir ve haklı bulunan kayıtlar kaldırılır.

### Lisans

[CC0 1.0](LICENSE): Kamu malı. Dilediğiniz gibi kullanabilir, değiştirebilir ve dağıtabilirsiniz.

---

## English

Sender lists compiled from spam and phishing messages received by our corporate e-mail infrastructure, shared so that other administrators dealing with the same senders can use them in their own filters.

### Files

| File | Contents |
|---|---|
| [`domains.txt`](domains.txt) | Domains that sent spam (one domain per line) |
| [`emails.txt`](emails.txt) | E-mail addresses that sent spam (one address per line) |
| [`disposable-domains.txt`](disposable-domains.txt) | Disposable / throwaway e-mail provider domains (for rejecting sign-ups and form submissions). Compiled in 2020; some domains may no longer be active. To list those that still have an MX record: `ruby tools/mxlookup.rb` |
| [`review-legit-domains.txt`](review-legit-domains.txt) | Domains seen as the sender of spam but which are **legitimate** (e.g. social networks, major mailbox providers, government bodies), most likely spoofed or abused. **Do not block them directly.** They are kept for reference only. |

The files have no comment or header lines. All entries are lowercased, de-duplicated and sorted alphabetically, so they can be imported as they are.

### Usage

Raw file URLs:

```
https://raw.githubusercontent.com/mrzcn/spam-sender-blocklist/main/domains.txt
https://raw.githubusercontent.com/mrzcn/spam-sender-blocklist/main/emails.txt
```

**Postfix** (`check_sender_access`):

```bash
awk '{print $0" REJECT"}' domains.txt emails.txt > /etc/postfix/sender_access
postmap /etc/postfix/sender_access
# main.cf: smtpd_sender_restrictions = check_sender_access hash:/etc/postfix/sender_access
```

**SpamAssassin** (4.x; use `blacklist_from` on older versions):

```bash
sed 's/^/blocklist_from *@/' domains.txt > local-blocklist.cf
sed 's/^/blocklist_from /' emails.txt >> local-blocklist.cf
```

**Microsoft 365, Google Workspace, Zoho Mail and similar:** import the lists into the "blocked senders / blocked domains" feature of the admin console. Limits on list length depend on the service and plan.

### Important notes

- Sender addresses are easily **spoofed**. An address or domain in these lists may have been abused without its real owner's knowledge.
- The lists are provided as-is, without any warranty. Review them before applying them to your environment. You are responsible for any false positives.
- If an **e-mail address**, **domain** or **company** is listed by mistake, or you want an entry removed, please [open an issue](../../issues/new). Requests are reviewed and justified entries are removed.

### License

[CC0 1.0](LICENSE): Public domain. Use, modify and redistribute freely.
