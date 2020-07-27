#-*- coding:utf8 -*-

# 导入selenium2中的webdriver库
from selenium import webdriver
import time 

# 实例化出一个Chrome浏览器 
driver = webdriver.Chrome()

# 设置浏览器窗口的位置和大小
driver.set_window_position(20,40)
driver.set_window_size(1100,700)

# 打开一个页面（琉璃酸酸登录页）
driver.get("https://liulisusu.org/user")

# 登录表单在页面的框架中中，所以要切换到该框架
#driver.switch_to_frame('auth-main auth-row auth-col-one')

# 通过使用选择器选择到表单元素进行模拟输入和点击按钮提交
#driver.find_element_by_id('switcher_plogin').click()
driver.find_element_by_id('email').clear()# 清空输入框
driver.find_element_by_id('email').send_keys('2248367567@qq.com')# 账号
driver.find_element_by_id('passwd').clear()# 清空输入框
driver.find_element_by_id('passwd').send_keys('a978660344')# password
driver.find_element_by_id('login').click()

# 休眠2秒
time.sleep(2)

# 点击签到按钮
driver.find_element_by_id('checkin').click()
# TODO:签到点击未测试

# 获取签到结果
#result = driver.find_element_by_id("checkin-msg").text
#print(result)
# TODO:未成功

# 退出窗口
driver.quit()
# TODO:出现异常依旧执行退出窗口