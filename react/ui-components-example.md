# Примеры UI компонентов в React, typescript, TailwindCSS.

### Главное:

* **Читаемость.** Читается не как div с набором классов, а сразу понятно что это - КАРТОЧКА. И не надо постоянно читать длинные tailwind классы.
* **Кастомизируемость.** Все классы закрыты для чтения, но снаружи кастомизирюутся всё равно, благодоря className пропу
* **Композиция.** Card - Это просто переиспользуемая обертка которая позволяет выделять какие то зоны поближе к пользователю, а внутри может быть что угодно - форма, какая то информация и так далее.
* **Типизация.** Все что можно передать в div - можно передать в Card компонент благодоря деструктуризации и типизации пропсов
* Использование ТОЛЬКО конфигурируемых переменных. py-6, зависит от пермеменной spacing в конфигурационном css файле, бекграунд карты зависит на цвет который описан в css как --card ну и так далее. Мы могли бы напрямую писать цвета, но тогда бы мы лишились главного - **унифицированных стилей, которые можно конфигурировать**

---

## Код

```tsx
import React from "react";

export function Card({
  children,
  className,
  ...props
}: {
  children: React.ReactNode;
  className?: string;
} & React.ComponentProps<"div">) {
  return (
    <div
      className={
        "py-6 bg-card border-border border rounded-md min-w-md flex flex-col " +
        (className ?? "")
      }
      {...props}
    >
      {children}
    </div>
  );
}

export function CardHeader({
  children,
  className,
  ...props
}: {
  children: React.ReactNode;
  className?: string;
} & React.ComponentProps<"div">) {
  return (
    <div className={(className ?? "") + " px-6 flex flex-col"} {...props}>
      {children}
    </div>
  );
}
