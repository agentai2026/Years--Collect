---
title: "python 写的学生成绩统计系统"
published: 2026-12-05
description: "基于 Python 的命令行版成绩统计软件。这个程序支持循环输入学生信息，并在输入结束后自动计算平均分、最高分、最低分，还能根据成绩进行等级评定。 程序亮点说明： [*]防崩溃机制：在输入成绩时使用了 try...except，如果用户不小心输入了字母或符号，程序会提示错误 ..."
image: ""
tags: ["采集", "吾爱"]
category: "资讯精选"
draft: false
lang: ""
author: "lqf0126"
sourceLink: "https://www.52pojie.cn/thread-2141274-1-1.html"
---

> 转载自 [吾爱](https://www.52pojie.cn/thread-2141274-1-1.html)，已尽量保留原文正文；如有缺漏请以原文为准。侵权联系删除。

基于 Python 的
**命令行版成绩统计软件**。这个程序支持循环输入学生信息，并在输入结束后自动计算平均分、最高分、最低分，还能根据成绩进行等级评定。

**程序亮点说明：**
**防崩溃机制**：在输入成绩时使用了 try...except，如果用户不小心输入了字母或符号，程序会提示错误并要求重新输入，而不是直接报错退出。**边界检查**：限制了成绩必须在 0-100 之间。**优雅退出**：输入 q 即可结束录入并生成报表，如果没输入任何数据就按 q，程序会给出警告并继续等待输入。**并列处理**：如果有多个人考了最高分或最低分，程序会把他们的名字都打印出来。

 import tkinter as tk

from tkinter import ttk, messagebox, filedialog

import csv

import os

class GradeStatisticsApp:

    def __init__(self, root):

        self.root = root

        self.root.title("&#128202; 学生成绩统计系统 (主讲老师：刘老师)")

        self.root.geometry("650x550")

        self.root.minsize(600, 500)

        # 存储学生数据的列表

        self.students = []

        # 设置全局字体和样式

        style = ttk.Style()

        style.configure("TLabel", font=("Microsoft YaHei", 10))

        style.configure("TButton", font=("Microsoft YaHei", 10), padding=5)

        style.configure("Header.TLabel", font=("Microsoft YaHei", 12, "bold"))

        # --- 1. 顶部输入区域 ---

        input_frame = ttk.Frame(root, padding=10)

        input_frame.pack(fill=tk.X)

        ttk.Label(input_frame, text="姓名:").grid(row=0, column=0, padx=5, pady=5)

        self.name_entry = ttk.Entry(input_frame, width=15)

        self.name_entry.grid(row=0, column=1, padx=5, pady=5)

        ttk.Label(input_frame, text="成绩:").grid(row=0, column=2, padx=5, pady=5)

        self.score_entry = ttk.Entry(input_frame, width=10)

        self.score_entry.grid(row=0, column=3, padx=5, pady=5)

        ttk.Button(input_frame, text="&#10133; 确定输入", command=self.add_student).grid(row=0, column=4, padx=10, pady=5)

        # 绑定回车键，方便快速录入

        self.root.bind('', lambda event: self.add_student())

        # --- 2. 中部列表展示区 ---

        list_frame = ttk.Frame(root, padding=10)

        list_frame.pack(fill=tk.BOTH, expand=True)

        columns = ("name", "score", "grade")

        self.tree = ttk.Treeview(list_frame, columns=columns, show="headings", height=15)

        self.tree.heading("name", text="学生姓名")

        self.tree.heading("score", text="成绩")

        self.tree.heading("grade", text="等级评定")

        self.tree.column("name", width=150, anchor=tk.CENTER)

        self.tree.column("score", width=100, anchor=tk.CENTER)

        self.tree.column("grade", width=100, anchor=tk.CENTER)

        scrollbar = ttk.Scrollbar(list_frame, orient=tk.VERTICAL, command=self.tree.yview)

        self.tree.configure(yscrollcommand=scrollbar.set)

        self.tree.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

        # --- 3. 底部统计与操作区 ---

        bottom_frame = ttk.Frame(root, padding=10)

        bottom_frame.pack(fill=tk.X)

        self.stats_label = ttk.Label(bottom_frame, text="&#128200; 统计信息: 等待录入数据...",

                                     wraplength=550, justify=tk.LEFT)

        self.stats_label.pack(anchor=tk.W, pady=5)

        btn_frame = ttk.Frame(bottom_frame)

        btn_frame.pack(fill=tk.X, pady=10)

        ttk.Button(btn_frame, text="&#128465;&#65039; 清空所有数据", command=self.clear_data).pack(side=tk.LEFT, padx=5)

        ttk.Button(btn_frame, text="&#128229; 导出为 Excel 文件", command=self.export_to_excel).pack(side=tk.RIGHT, padx=5)

    def get_grade(self, score):

        """根据分数返回等级"""

        if score >= 90: return "优秀"

        elif score >= 80: return "良好"

        elif score >= 60: return "及格"

        else: return "不及格"

    def add_student(self):

        """添加学生到列表"""

        name = self.name_entry.get().strip()

        score_str = self.score_entry.get().strip()

        # 基础校验

        if not name or not score_str:

            messagebox.showwarning("提示", "姓名和成绩不能为空！")

            return

        try:

            score = float(score_str)

            if not (0 = 60) / total * 100

        stats_text = (f"&#128200; 统计信息: 共 {total} 人 | "

                      f"平均分: {avg:.2f} | "

                      f"最高分: {max_s} | "

                      f"最低分: {min_s} | "

                      f"及格率: {pass_rate:.1f}%")

        self.stats_label.config(text=stats_text)

    def clear_data(self):

        """清空数据"""

        if messagebox.askyesno("确认", "确定要清空所有已录入的数据吗？"):

            self.students.clear()

            for item in self.tree.get_children():

                self.tree.delete(item)

            self.update_statistics()

    def export_to_excel(self):

        """导出为 CSV 格式 (Excel可直接打开)"""

        if not self.students:

            messagebox.showinfo("提示", "当前没有数据可以导出！")

            return

        # 弹出保存文件对话框

        file_path = filedialog.asksaveasfilename(

            title="保存成绩表",

            defaultextension=".csv",

            filetypes=[("Excel 兼容文件", "*.csv"), ("所有文件", "*.*")],

            initialfile="学生成绩统计.csv"

        )

        if file_path:

            try:

                # 使用 utf-8-sig 编码，防止 Excel 打开中文乱码

                with open(file_path, 'w', newline='', encoding='utf-8-sig') as f:

                    writer = csv.DictWriter(f, fieldnames=["name", "score", "grade"])

                    writer.writeheader()

                    writer.writerows(self.students)

                messagebox.showinfo("成功", f"文件已成功导出到:\n{file_path}")

                # 询问是否直接打开文件夹

                if messagebox.askyesno("完成", "是否打开文件所在文件夹？"):

                    os.startfile(os.path.dirname(file_path))

            except Exception as e:

                messagebox.showerror("导出失败", f"发生错误: {str(e)}")

# 启动程序

if __name__ == "__main__":

    root = tk.Tk()

    app = GradeStatisticsApp(root)

    root.mainloop()

---

[查看原文](https://www.52pojie.cn/thread-2141274-1-1.html)
