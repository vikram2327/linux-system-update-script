# 📝 Pull Request Template

## 📌 Description
Please provide a clear and concise description of what this PR does:  
- What problem does it solve?  
- What feature does it add?  
- Why is it needed?  

---

## ✅ Checklist

Please ensure your PR meets the following requirements:

- [ ] Code follows project’s **Bash style** and uses functions + `log` for output  
- [ ] Script tested on **Debian/Ubuntu** without errors  
- [ ] Logs created successfully in `/var/log/update-system/`  
- [ ] Log rotation works correctly (max 10 logs kept)  
- [ ] Summary report shows correct counts (upgrades, warnings, errors)  
- [ ] Works with both `--full` and individual flags  
- [ ] **Documentation updated** (README, if necessary)  
- [ ] **Release Notes updated** (`releases/x.y.z.md`)  
- [ ] **Changelog updated** (`changelog/x.y.z.md`)  
- [ ] `RELEASES.md` and `CHANGELOG.md` indexes updated  

---

## 🔍 Type of Change

- [ ] 🐛 Bug fix  
- [ ] ✨ New feature  
- [ ] ♻️ Refactor / Code improvement  
- [ ] 📖 Documentation update  
- [ ] ⚡ Performance improvement  
- [ ] 🔒 Security fix  

---

## 🚀 Related Issues

Closes # (issue number if applicable)  

---

## 🙌 Additional Notes

Add any extra information for reviewers (screenshots, logs, commands, etc.)
